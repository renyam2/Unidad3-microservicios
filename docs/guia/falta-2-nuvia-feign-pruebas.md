# Falta 2 — Nuvia: Pruebas funcionales de MS-B + Feign (con Aldair ausente)

**Integrante:** Nuvia
**Área:** MS-A + MS-B (el bloque MS-B + Feign fue de Aldair → cubre Nuvia temporalmente)
**Objetivo:** verificar y capturar evidencias del flujo MS-B → Feign → MS-A (token propagado), que es la prueba más frágil del sistema y debe poder responderse en la presentación.

**Archivos a editar:** ninguno (solo verificación) — capturas van a `docs/guia/evidencias/` (crear carpeta).

---

## Paso 1 — git pull

```bash
git pull origin main
```

## Paso 2 — Verificar estado de servicios

```bash
docker compose ps
docker compose logs --tail 30 ms-a ms-b gateway
```

Esperado: 7 servicios UP y healthy.

## Paso 3 — Obtener token OAuth2

```bash
TOKEN=$(curl -s -X POST http://localhost:9000/oauth2/token \
  -d "grant_type=password&username=user&password=pass123&client_id=frontend&client_secret=frontend-secret&scope=read" \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['access_token'])")
echo "TOKEN: ${TOKEN:0:40}..."
```

## Paso 4 — Crear un registro en MS-A (vía Gateway)

```bash
curl -s -X POST http://localhost:8083/api/ENTITYA \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nombreA":"RegistroA-Test"}'
```

Debe responder `201` con un JSON incluyendo `id` (ej. `{"id":1,"nombreA":"RegistroA-Test"}`). Anota el `id` del registro.

## Paso 5 — Crear un registro en MS-B asociado a ese MS-A (flujo Feign)

```bash
curl -s -X POST http://localhost:8083/api/ENTITYB \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nombreB":"RegistroB-Test","entityAIds":[1]}'   # reemplazar 1 por el id real de MS-A
```

Debe responder `201`. Luego lee el registro B con sus datos A resueltos por Feign:

```bash
curl -s -H "Authorization: Bearer $TOKEN" http://localhost:8083/api/ENTITYB/1
```

Respuesta esperada (200): `{"id":1,"nombreB":"RegistroB-Test","entityAIds":[1], ...}` donde los datos A (vía Eureka + Feign + propaga Token) aparecen en la respuesta si el servicio lo expone. Verifica en `logs` que MS-B hace la llamada a MS-A (`by-ids`) sin 401.

## Paso 6 — Captura de evidencia (obligatorio para la presentación)

Tomar capturas de pantalla o guardar salidas de terminal en:

```
docs/guia/evidencias/nuvia_02_ms-b-feign.txt   # salida de los curl de pasos 4–5
```

Y mostrar en la presentación: el curl de `ENTITYB` con `entityAIds`, y la respuesta con los datos resueltos por Feign (evidencia de que el token viaja MS-B → MS-A).

## Paso 7 — Smoke test de todo el flujo (opcional)

```bash
curl -s -H "Authorization: Bearer $TOKEN" http://localhost:8083/api/ENTITYA
curl -s -o /dev/null -w "sin token ENTITYA: %{http_code}\n" http://localhost:8083/api/ENTITYA
```

Esperado: `200` con token, `401` sin token.

## Paso 8 — Entrega

```bash
git add docs/guia/evidencias/nuvia_02_ms-b-feign.txt
git commit -m "docs(ms-b): evidencias de prueba MS-A + Feign (Nuvia)"
git push origin main
```

**Entregar a Ariadna:** el txt/capturas para que entren en el PDF de evidencias.
**Entregar a Daniel:** confirmación de que el flujo MS-B+Feign+MS-A funciona con tokens reales.
