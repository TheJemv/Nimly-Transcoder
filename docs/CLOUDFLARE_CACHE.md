# Cachear segmentos HLS en Cloudflare (opcional, recomendado)

Hoy los `.ts` se sirven desde Supabase a través del tunnel de Cloudflare, pero
Cloudflare **no los cachea** por defecto: cada viewer baja cada segmento directo
de tu origen. Con un uplink de 10 Mbps eso limita a ~2 viewers concurrentes.

Con una **Cache Rule** en el dashboard de Cloudflare, el edge guarda cada
segmento y los demás viewers lo reciben desde el edge (0 bytes de tu uplink).
El ahorro típico es **~85–90% del egress de origen** cuando cada video se ve
varias veces.

## Regla

Dashboard de Cloudflare → tu zona (`platosmart.com`) → **Caching → Cache Rules
→ Create rule**.

- **Name:** `Nimly HLS segments`
- **When incoming requests match** (Custom filter expression):

  ```
  (http.host eq "supabase.platosmart.com" and starts_with(http.request.uri.path, "/storage/v1/object/sign/media-hls/") and ends_with(http.request.uri.path, ".ts"))
  ```

  (Ajustá el host si tu `PUBLIC_SUPABASE_URL` usa otro dominio.)

- **Cache eligibility:** `Eligible for cache`
- **Edge TTL:** `Ignore cache-control header and use this TTL` →
  `1 year` (los segmentos son inmutables: `Cache-Control: public,
  max-age=31536000, immutable`; o dejá `Use cache-control header if present`).
- **Browser TTL:** `Respect origin` (o el default).
- **Cache key → Query string:** `Ignore query string`

  Esto es clave: los signed URLs de cada viewer llevan un `?token=...` distinto,
  así que si el query entra en la cache key cada viewer sería un miss y no se
  compartiría nada. Ignorándolo, todos comparten el mismo objeto cacheado.

Guardá y esperá ~1 minuto a que propague.

## Verificar

```bash
# 1ra vez: MISS (va al origen)
curl -sI "<url-firmada-de-un-.ts>" | grep -i -E 'cf-cache-status|age'
# 2da vez (mismo path, aunque el token sea otro): HIT (lo sirve el edge)
curl -sI "<url-firmada-de-un-.ts>" | grep -i -E 'cf-cache-status|age'
```

Deberías ver `cf-cache-status: MISS` y luego `cf-cache-status: HIT`.

## Consideraciones

- **Privacidad:** con query ignorado, el edge puede servir un segmento cacheado
  sin revalidar el token. El acceso ya se controla en el playlist (JWT + permiso
  por post/story), y los paths incluyen UUIDs no adivinables, así que el riesgo
  es bajo. Si necesitás control estricto por token, usá `SEGMENT_PROXY=true` y
  cacheá en tu propia API en vez de en Cloudflare.
- **Re-transcode:** si un job se reintenta y reescribe los mismos `seg_*.ts`
  (mismo `target_id`), el edge puede seguir sirviendo la versión anterior. En
  ese caso purgá por URL/prefijo desde el dashboard (Caching → Configuration →
  Purge Cache → Custom Purge).
- El `index.m3u8` **no** se cachea en el edge (tiene auth por header y
  `Cache-Control: private, no-store`); ya se cachea en memoria en la Media API
  (`PLAYLIST_CACHE_SECONDS`, default 300s).
