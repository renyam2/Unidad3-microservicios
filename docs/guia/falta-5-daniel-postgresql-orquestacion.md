# Falta 5 — Daniel: Servidor de base de datos (PostgreSQL) + orquestación

**Integrante:** Daniel
**Área:** Eureka + Docker + compose + integración end-to-end (orquestación)
**Objetivo:** agregar un **servidor de base de datos** explícito al despliegue (la rúbrica lo exige). Hoy MS-A/MS-B usan H2 embebido (archivos en volúmenes). Cambia MS-A/MS-B a PostgreSQL.

**Archivos a editar:**

1. `compose.yaml` (añadir servicio `postgres`, env vars en ms-a/ms-b, depend_on postgres)
2. `MS-A/src/main/resources/application.properties`
3. `MS-B/src/main/resources/application.properties`

---

## Paso 1 — git pull

```bash
git pull origin main
```

## Paso 2 — Añadir servicio PostgreSQL en `compose.yaml`

En la sección `volumes:`, añadir:

```yaml
  postgres-data:
```

En la sección `services:` (antes del servicio `eureka`), añadir:

```yaml
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: msa
      POSTGRES_PASSWORD: msa-secret
      POSTGRES_DB: unita3
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks: [microservicios]
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U msa -d unita3"]
      interval: 10s
      timeout: 5s
      start_period: 20s
      retries: 10
```

## Paso 3 — Configurar MS-A

En `MS-A/src/main/resources/application.properties`, reemplazar el bloque de H2:

**Reemplazar:**

```properties
# Base de datos H2 local en archivo para conservar los datos entre reinicios.
spring.datasource.url=jdbc:h2:file:./data/msa_db
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

**Por:**

```properties
# Base de datos PostgreSQL en servicio dedicado (env por entorno).
spring.datasource.url=${DATASOURCE_URL:jdbc:postgresql://localhost:5432/unita3}
spring.datasource.driver-class-name=org.postgresql.Driver
spring.datasource.username=${DATASOURCE_USER:msa}
spring.datasource.password=${DATASOURCE_PASSWORD:msa-secret}
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.h2.console.enabled=false
```

En `compose.yaml`, servicio `ms-a`: cambiar `environment` para usar env vars de PostgreSQL y agregar `postgres` a `depends_on`:

```yaml
    environment:
      EUREKA_URL: http://eureka:8761/eureka/
      AUTH_ISSUER_URI: http://auth-server:9000
      AUTH_JWKS_URI: http://auth-server:9000/oauth2/jwks
      DATASOURCE_URL: jdbc:postgresql://postgres:5432/unita3
      DATASOURCE_USER: msa
      DATASOURCE_PASSWORD: msa-secret
```

Y en `depends_on` de `ms-a`, antes de eureka/auth-server:

```yaml
      postgres:
        condition: service_healthy
```

## Paso 4 — Configurar MS-B

En `MS-B/src/main/resources/application.properties`, reemplazar:

```properties
spring.datasource.url=${DATASOURCE_URL:jdbc:h2:file:./data/msbDB}
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=${DATASOURCE_USER:sa}
spring.datasource.password=${DATASOURCE_PASSWORD:}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

**Por:**

```properties
spring.datasource.url=${DATASOURCE_URL:jdbc:postgresql://localhost:5432/unita3}
spring.datasource.driver-class-name=org.postgresql.Driver
spring.datasource.username=${DATASOURCE_USER:msa}
spring.datasource.password=${DATASOURCE_PASSWORD:msa-secret}
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.h2.console.enabled=false
```

En `compose.yaml`, servicio `ms-b`: cambiar `environment` (mismos vars) y añadir `postgres` a `depends_on` (antes de ms-a):

```yaml
    environment:
      EUREKA_URL: http://eureka:8761/eureka/
      AUTH_ISSUER_URI: http://auth-server:9000
      AUTH_JWKS_URI: http://auth-server:9000/oauth2/jwks
      DATASOURCE_URL: jdbc:postgresql://postgres:5432/unita3
      DATASOURCE_USER: msa
      DATASOURCE_PASSWORD: msa-secret
    volumes: []  # quitar ms-b-data si no hay datos H2 (o dejarla vacía)
```

> El volumen `ms-a-data` / `ms-b-data` deja de usarse si MS-A y MS-B ya usan PostgreSQL; se puede eliminar del `volumes:` de compose.yaml y dejar el nombre para no romper la referencia del volumen, o borrarlos por completo. Lo recomendable: eliminar los dos volúmenes de H2 si ya no hay H2.
>
> **Nota crítica:** ambos MS comparten la BD `unita3` y las mismas tablas si los nombres de tablas chocan; si hubiera choque, usar `msa` y `msb` como **bases separadas** (POSTGRES_DB: ms_a y ms_b por servicio). Si vas con una sola BD, verificar que los nombres de entidades son distintos (EntityA vs EntityB) — deberían serlo.

## Paso 5 — Verificar orquestación completa

```bash
docker compose down -v          # limpio (H2 en volúmenes ya no se usa)
docker compose up -d --build
docker compose ps               # 8 servicios (postgres, eureka, auth-server, ms-a, ms-b, gateway, frontend, frontend-react)
docker compose logs --tail 20 postgres ms-a ms-b
```

Verificar que MS-A y MS-B registren en Eureka y responden:

```bash
TOKEN=$(curl -s -X POST http://localhost:9000/oauth2/token \
  -d "grant_type=password&username=user&password=pass123&client_id=frontend&client_secret=frontend-secret&scope=read" \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['access_token'])")
curl -s -H "Authorization: Bearer $TOKEN" http://localhost:8083/api/ENTITYA
curl -s -H "Authorization: Bearer $TOKEN" http://localhost:8083/api/ENTITYB
```

Esperado: `200` con array (posiblemente vacío o `[]`), sin errores de conexión a BD en los logs.

## Paso 6 — Entrega

```bash
git add compose.yaml MS-A/src/main/resources/application.properties MS-B/src/main/resources/application.properties
git commit -m "feat(compose): servidor de base de datos PostgreSQL y migración MS-A/MS-B"
git push origin main
```

**Entregar a Ariadna:** capturas de `docker compose ps` (con postgres) + `docker logs` de postgres/ms-a/ms-b + `compose.yaml` final.
**Entregar a todos:** confirmación de que la orquestación completa funciona con PostgreSQL.

---

## Notas para la presentación

- El stack ahora tiene **8 servicios**: postgres, eureka, auth-server, ms-a, ms-b, gateway, frontend, frontend-react.
- Orquestación coordinada: postgres → eureka → auth-server → ms-a/ms-b → gateway → frontends (healthchecks + `depends_on service_healthy`).
- Evidencia de balanceo en Gateway: ver Fernanda.
- Si algo no levanta, revisar `docker compose logs postgres` primero (es la causa más común).
