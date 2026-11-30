# Gateway (API Gateway)

Spring Cloud Gateway webmvc con descubrimiento por Eureka. Puerto **8083**.

## Construir

```bash
JAVA_HOME=/usr/lib/jvm/java-27-openjdk ./mvnw clean package
docker build -t gateway:0.0.1-SNAPSHOT .
```

## Ejecutar

```bash
docker run -d --name gateway -p 8083:8083 \
  -e EUREKA_URL=http://eureka:8761/eureka/ \
  -e CORS_ALLOWED_ORIGINS=http://localhost:5500 \
  gateway:0.0.1-SNAPSHOT
```

## Variables de entorno

| Variable | Default | Descripción |
|---|---|---|
| `EUREKA_URL` | `http://localhost:8761/eureka/` | URL de Eureka (en compose: `http://eureka:8761/eureka/`) |
| `EUREKA_REGISTER` | `false` | Registrar el Gateway en Eureka (normalmente desactivado) |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5500` | Orígenes permitidos por CORS, separados por comas |

El YAML mapea el entorno `CORS_ALLOWED_ORIGINS` a la propiedad `cors.allowed-origins`, que lee `CorsConfig`.

## Rutas (vía `lb://`)

- `/oauth2/**` → `AUTH-SERVER` (puerto 9000)
- `/api/ENTITYA/**` → `MS-A` (puerto 8081)
- `/api/ENTITYB/**` → `MS-B` (puerto 8082)

Los servicios deben registrarse en Eureka con sus nombres de `spring.application.name`
(`auth-server`, `MS-A`, `MS-B`). Si Eureka no está disponible, el Gateway arranca igual,
pero las rutas no resolverán hasta que los servicios aparezcan en Eureka.
