# Falta 3 — Fernanda: Pruebas formales de Gateway (balanceo, CORS, rutas)

**Integrante:** Fernanda
**Área:** Gateway + CORS
**Objetivo:** verificar y capturar evidencias de balanceo de carga (lb://MS-A / lb://MS-B), CORS y rutas del Gateway, que son parte central de la rúbrica ("balanceo de carga (con apigateway)").

**Archivos a editar:** ninguno (solo verificación y capturas) — capturas van a `docs/guia/evidencias/`.

---

## Paso 1 — git pull

```bash
git pull origin main
```

## Paso 2 — Verificar ruteo dinámico vía Eureka (balanceo de carga)

El Gateway usa `lb://MS-A` y `lb://MS-B` (resolución dinámica vía Eureka). Verificar que responde según la instancia registrada en Eureka.

```bash
TOKEN=$(curl -s -X POST http://localhost:9000/oauth2/token \
  -d "grant_type=password&username=user&password=pass123&client_id=frontend&client_secret=frontend-secret&scope=read" \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['access_token'])")

# Llamadas por el Gateway (deben ir a los MS correspondientes, vía lb://)
curl -s -H "Authorization: Bearer $TOKEN" http://localhost:8083/api/ENTITYA
curl -s -H "Authorization: Bearer $TOKEN" http://localhost:8083/api/ENTITYB

# Ver registros en Eureka (UI)
curl -s http://localhost:8761/eureka/apps | grep -o '<td>[^<]*MS-A[^<]*</td>' | head -5
```

Capturar salida: `docs/guia/evidencias/fernanda_03_gateway-lb.txt`

## Paso 3 — Verificar CORS

```bash
curl -s -i -X OPTIONS http://localhost:8083/api/ENTITYA \
  -H "Origin: http://localhost:5500" \
  -H "Access-Control-Request-Method: GET" \
  -H "Access-Control-Request-Headers: authorization" | head -30
```

Esperado: respuesta con `Access-Control-Allow-Origin: http://localhost:5500` y `Access-Control-Allow-Headers: authorization, content-type`
(según `CorsConfig` y `CORS_ALLOWED_ORIGINS`). Capturar: `docs/guia/evidencias/fernanda_04_cors.txt`

## Paso 4 — Verificar rutas no autenticadas (401) y rutas públicas

```bash
curl -s -o /dev/null -w "sin token ENTITYA: %{http_code}\n" http://localhost:8083/api/ENTITYA
curl -s -o /dev/null -w "sin token ENTITYB: %{http_code}\n" http://localhost:8083/api/ENTITYB
```

Esperado: `401` en ambos.

## Paso 5 — Verificar `application.yml` del Gateway (rutas + cortes)

Mostrar `Gateway/src/main/resources/application.yml` (rutas `/api/ENTITYA/**`, `/api/ENTITYB/**`, `/oauth2/**` con `lb://` o forward).

Capturar con `cat Gateway/src/main/resources/application.yml` → `docs/guia/evidencias/fernanda_05_gateway-yml.txt`

## Paso 6 — Entrega

```bash
git add docs/guia/evidencias/fernanda_03_gateway-lb.txt docs/guia/evidencias/fernanda_04_cors.txt docs/guia/evidencias/fernanda_05_gateway-yml.txt
git commit -m "docs(gateway): evidencias de balanceo, CORS y rutas (Fernanda)"
git push origin main
```

**Entregar a Ariadna:** los txt para el PDF de evidencias (sección "Balanceo de carga / Gateway").
**Entregar a Daniel:** confirmación de que el balanceo funciona y las evidencias.
