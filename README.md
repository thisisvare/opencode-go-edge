# opencode-go-edge

Relé nginx en Railway para OpenCode Go.

Recibe lo que envía `opencode-go-proxy` (rutas ya compuestas con `/inference/go`)
y lo reenvía a `https://opencode.ai`, preservando método, headers, body y SSE.

- Escucha en `$PORT` (8080).
- `/healthz` responde localmente, sin salir a internet.
- `PROXY_TOKEN` (variable de Railway) exige el header `x-proxy-token` en todas
  las rutas bajo `/`.
- El upstream se resuelve en cada request (`resolver` + `proxy_pass` con
  variable), así un cambio de IP de Cloudflare no queda cacheado de por vida.
- `proxy_ssl_verify on` valida el certificado de `opencode.ai`, el mismo host
  por el que viaja el `Authorization` del cliente.

## Por qué no hay `map`

La versión anterior comparaba con un `map`:

```nginx
map $http_x_proxy_token $token_ok {
  default 0;
  "${PROXY_TOKEN}" 1;
}
```

Con un token de más de 32 caracteres nginx falla al arrancar:

```
[emerg] could not build map_hash, you should increase map_hash_bucket_size
```

`map_hash_bucket_size` es 64 bytes y la clave incluye el valor completo del
token. La comparación directa (`if ($http_x_proxy_token != "${PROXY_TOKEN}")`)
no construye ninguna tabla hash, así que funciona con cualquier longitud.

## Uso

```powershell
UPSTREAM_BASE=https://<dominio>.up.railway.app/inference/go
UPSTREAM_HEADERS={"x-proxy-token":"<TOKEN>"}
```

Ambas variables van en el proxy local, no en `chatLanguageModels.json`.

## Validar el template

```powershell
docker run --rm -e PORT=8080 -e PROXY_TOKEN=test `
  -v "${PWD}/nginx/default.conf.template:/etc/nginx/templates/default.conf.template:ro" `
  nginx:1.27-alpine nginx -t
```
