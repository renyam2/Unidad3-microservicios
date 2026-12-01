# MS-B — Microservicio B (Spring Boot + H2 + Eureka + Feign)

Microservicio equivalente a MS-A, con integración a MS-A mediante OpenFeign.

- Entidad **EntityB** con campos `id` y `nombreB`, más tabla intermedia `entity_b_entity_a`.
- Paquetes `controller`, `dto`, `entity`, `repository`, `service`, `client`, `config`, `feignconfig` bajo `com.universidad.msb`.
- Nombre en Eureka: `MS-B`.
- Puerto: **8082** (MS-A usa 8081, Eureka 8761).
- Base de datos H2: **msbDB**, URL `jdbc:h2:file:./data/msbDB` (override con `DATASOURCE_URL`).
- API: `http://localhost:8082/api/ENTITYB`.

## Rutas de la API
- Gateway usa `/api/ENTITYB/**`. El controller también acepta `/api/entity-b` y `/api/b` por compatibilidad.

| Operación | Método | Ruta | JSON |
|---|---|---|---|
| Crear | POST | `/api/ENTITYB` | `{ "nombreB": "Prueba B", "entityAIds": [1] }` |
| Listar | GET | `/api/ENTITYB` | sin body |
| Buscar | GET | `/api/ENTITYB/{id}` | sin body |
| Editar | PUT | `/api/ENTITYB/{id}` | `{ "nombreB": "B actualizado", "entityAIds": [2] }` |
| Eliminar | DELETE | `/api/ENTITYB/{id}` | sin body |

## Relación con MS-A (OpenFeign)
`ClientFeignMSA` llama a `POST /api/entity-a/by-ids` de MS-A (descubrimiento por Eureka) para resolver los nombres de las `ENTITY_A` relacionadas. El header `Authorization` del request original se propaga vía `FeignTokenConfig`, de modo que MS-A valida el mismo JWT.

## Ejecución local

1. Inicia Eureka Server (`http://localhost:8761`).
2. En esta carpeta MS-B:

```powershell
.\mvnw.cmd spring-boot:run   # Windows (PowerShell)
```
para bash/Linux:

```bash
./mvnw spring-boot:run
```

## Consola H2

Abre `http://localhost:8082/h2-console`:
- JDBC URL: `jdbc:h2:file:./data/msbDB`
- Username: `sa`
- Password: vacío
- SQL: `SELECT * FROM ENTITY_B;`

## Variables de entorno

| Variable | Default local | Uso |
|---|---|---|
| `EUREKA_URL` | `http://localhost:8761/eureka/` | URL de Eureka (compose: `http://eureka:8761/eureka/`) |
| `AUTH_ISSUER_URI` | `http://localhost:9000` | Issuer JWT de AuthServer (compose: `http://auth-server:9000`) |
| `AUTH_JWKS_URI` | `http://localhost:9000/oauth2/jwks` | JWK set de AuthServer (compose: `http://auth-server:9000/oauth2/jwks`) |
| `DATASOURCE_URL` | `jdbc:h2:file:./data/msbDB` | URL JDBC |
| `DATASOURCE_USER` / `DATASOURCE_PASSWORD` | `sa` / (vacío) | Credenciales |

## Docker

```bash
docker build -t ms-b:latest .
docker run --rm -p 8082:8082 \
  -e EUREKA_URL=http://eureka:8761/eureka/ \
  -e AUTH_ISSUER_URI=http://auth-server:9000 \
  -e AUTH_JWKS_URI=http://auth-server:9000/oauth2/jwks \
  ms-b:latest
```

El Dockerfile es multi-stage: compila el JAR en la etapa `build` y solo copia el artefacto a la imagen final.

## Estructura

```text
MS-B/
├─ pom.xml
├─ Dockerfile
├─ .dockerignore
├─ src/main/resources/application.properties
└─ src/main/java/com/universidad/msb/
   ├─ MsBApplication.java
   ├─ controller/EntityBController.java
   ├─ dto/ (EntityBRequest, EntityBResponse, EntityBDtoList, EntityADto)
   ├─ entity/ (EntityB, EntityBEntityA)
   ├─ repository/EntityBRepository.java
   ├─ service/EntityBService.java
   ├─ client/ClientFeignMSA.java
   ├─ config/SecurityConfig.java
   └─ feignconfig/FeignTokenConfig.java
```
