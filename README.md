# opencode-go-edge

Rel? nginx en Railway para OpenCode Go.

Recibe lo que env?a `opencode-go-proxy` (rutas ya compuestas con `/inference/go`)
y lo reenv?a a `https://opencode.ai`, preservando m?todo, headers, body y SSE.

- Escucha en `$PORT` (8080).
- `/healthz` responde localmente, sin salir a internet.
- `PROXY_TOKEN` (variable de Railway) exige el header `x-proxy-token`.

Uso: `UPSTREAM_BASE=https://<dominio>.up.railway.app/inference/go`
