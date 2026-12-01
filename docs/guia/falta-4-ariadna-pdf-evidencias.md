# Falta 4 — Ariadna: PDF único de evidencias de la rúbrica

**Integrante:** Ariadna
**Área:** Frontends + PDF de evidencias + presentación
**Objetivo:** consolidar UNA sola documentación PDF con una sección por objetivo de la rúbrica, con capturas reales del despliegue y funcionamiento (la entrega que hoy está dispersa en `docs/API_Gateway_evidencias.pdf`, `evidencias_fase1/`, `capturas_4_3/`).

**Archivos a crear:** `docs/EVIDENCIAS_RUBRICA_UNIDAD3.pdf`

---

## Paso 1 — git pull

```bash
git pull origin main
```

## Paso 2 — Recolectar evidencias (pedir a compañeros antes de armar el PDF)

- Elian (claves persistentes AuthServer) — token que sobrevive reinicio + capturas.
- Nuvia (MS-B + Feign) — `docs/guia/evidencias/nuvia_02_ms-b-feign.txt`.
- Fernanda (Gateway) — `docs/guia/evidencias/fernanda_03_gateway-lb.txt`, `fernanda_04_cors.txt`, `fernanda_05_gateway-yml.txt`.
- Daniel (orquestación/PostgreSQL) — capturas de `docker compose ps`, `docker logs`, `compose.yaml` final, verificación de orquestación.

Capturas propias (Ariadna — frontends):

```bash
# Estado de servicios
docker compose ps > /tmp/compose_ps.txt
# Frontend React y estático
curl -s -o /dev/null -w "frontend-react (5500): %{http_code}\n" http://localhost:5500/
curl -s -o /dev/null -w "frontend (3500): %{http_code}\n" http://localhost:3500/
```

## Paso 3 — Armar el documento (Markdown → PDF)

Estructura obligatoria por objetivo de la rúbrica:

| Sección | Contenido |
|---|---|
| 1. Orquestación (Docker Compose) | `docker compose ps`, `compose.yaml`, healthchecks + depends_on, volúmenes |
| 2. Registro de microservicios (Eureka) | UI `http://localhost:8761`, registros MS-A/MS-B/AuthServer/Gateway |
| 3. Balanceo de carga (API Gateway) | rutas `/api/ENTITYA/**`, `/api/ENTITYB/**` con `lb://`, CORS, request sin token (401) |
| 4. Servidor de autenticación (OAuth2/JWT) | login/token (RS256), verificación post-restart (Elian) |
| 5. Servidor de base de datos | PostgreSQL (Daniel) o justificación H2 + data en volumen |
| 6. Microservicios A y B | CRUD de MS-A, MS-B con Feign → MS-A (Nuvia) |
| 7. Frontends | Frontend React (5500) + estático (3500) en ejecución |
| 8. Enlace del repositorio | URL GitHub del proyecto |

Comandos sugeridos:

```bash
# Si pandoc está instalado:
pandoc EVIDENCIAS_RUBRICA_UNIDAD3.md -o EVIDENCIAS_RUBRICA_UNIDAD3.pdf --pdf-engine=xelatex

# Alternativa sin pandoc: abrir el Markdown en un editor/navegador y "Guardar como PDF"
```

Guardar el PDF en `docs/EVIDENCIAS_RUBRICA_UNIDAD3.pdf`.

## Paso 4 — Entrega

```bash
git add docs/EVIDENCIAS_RUBRICA_UNIDAD3.pdf docs/guia/evidencias/
git commit -m "docs(evidencias): PDF único con evidencias por sección de la rúbrica (Ariadna)"
git push origin main
```

**Entregar a todos:** el PDF para la presentación.
**Entregar a Daniel:** checklist final de la presentación (ensayo por área).
