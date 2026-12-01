# Unidad 3 - Microservicios con OAuth2 + API Gateway

Arquitectura de Eureka + Gateway + OAuth2 (AuthServer) + dos microservicios de dominio (MS-A, MS-B) + dos frontends (React y estático).

## Orden de orquestación (compose.yaml)

| Servicio | Puerto (host) | Rol |
|---|---|---|
| eureka | 8761 | Descubrimiento de microservicios |
| auth-server | 9000 | OAuth2 / JWT (iss `http://auth-server:9000`) |
| ms-a | internal (8081) | CRUD EntityA (H2 en volumen `ms-a-data`) |
| ms-b | internal (8082) | CRUD EntityB (H2 en volumen `ms-b-data`) |
| gateway | 8083 | Entry point único (`/oauth2/**`, `/api/ENTITYA/**`, `/api/ENTITYB/**`) |
| frontend-react | 5500 | React build servida por nginx |
| frontend | 3500 | Frontend estático (HTML/JS servido con nginx) |

Red compartida: `microservicios` (bridge). MS-A/MS-B no publican puertos (solo internos);
el navegador entra por Gateway (8083) y los frontends (5500 / 3500).

**Arranque coordinado**: cada servicio tiene un healthcheck y `depends_on` con
`condition: service_healthy` — eureka → auth-server → ms-a/ms-b → gateway → frontends.

## Arranque

```bash
docker compose up -d --build   # primer arranque con build
docker compose ps              # evidencia de los 7 servicios activos
docker compose down            # paro (volúmenes conservados)
docker compose down -v         # paro y borrado de volúmenes
```

## Variables de entorno

| Variable | Default | Uso |
|---|---|---|
| `EUREKA_URL` | `http://localhost:8761/eureka/` (compose: `http://eureka:8761/eureka/`) | Descubrimiento |
| `AUTH_ISSUER_URI` | `http://localhost:9000` (compose: `http://auth-server:9000`) | Issuer del JWT |
| `AUTH_REDIRECT_URI` | `http://localhost:5500/callback` | Redirect Authorization Code |
| `AUTH_JWKS_URI` | `http://localhost:9000/oauth2/jwks` (compose: `http://auth-server:9000/oauth2/jwks`) | Validación JWT en MS-A/MS-B |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5500` | Orígenes permitidos por el Gateway |
| `DATASOURCE_URL` | `jdbc:h2:file:./data/msa_db` / `jdbc:h2:file:./data/msbDB` | Persistencia H2 |
| `VITE_AUTH_SERVER` / `VITE_GATEWAY` / `VITE_REDIRECT_URI` | `http://localhost:9000` / `http://localhost:8083` / `http://localhost:5500/callback` | Build de Frontend-react |

## Flujo OAuth2

1. Navegador abre `http://localhost:5500` (Frontend-react).
2. `startLogin()` redirige a `/oauth2/authorize` (AuthServer) con `client_id=frontend`, scope `read`.
3. El AuthServer emite JWT RS256 (kid `auth-server-key`).
4. El Front-End negocia `POST /oauth2/token` vía Gateway (auth code o password grant).
5. El navegador llama `GET /api/ENTITYA` / `GET /api/ENTITYB` con `Authorization: Bearer <token>`.
6. Gateway enruta (`lb://MS-A`, `lb://MS-B`) y valida el JWT con el JWKS del AuthServer.

## Evidencia

`docker compose ps` muestra 7 servicios UP (todos healthy). `docker logs <servicio>` para detalle.
