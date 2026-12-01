# Falta 1 — Elian: Persistencia de las claves RSA del AuthServer

**Integrante:** Elian
**Área:** AuthServer + autenticación OAuth2/JWT
**Objetivo:** que los JWT firmados sigan siendo válidos tras reinicios de AuthServer (hoy la clave se genera en memoria en cada arranque → todos los tokens existentes se invalidan al reiniciar el servicio).

**Archivos a editar:**

1. `AuthServer/src/main/java/com/universidad/authserver/config/AuthorizationServerConfig.java`
2. `compose.yaml` (añadir volumen + env var)

---

## Paso 1 — git pull

```bash
git pull origin main
```

## Paso 2 — Reemplazar la Bean `rsaKeyPair()`

En `AuthorizationServerConfig.java`:

**Reemplazar:**

```java
    /**
     * Par RSA de 2048 bits en memoria, único para todo el servidor
     * (firma de JWTs, endpoint /oauth2/jwks y decodificación).
     */
    @Bean
    public KeyPair rsaKeyPair() throws Exception {
        KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
        generator.initialize(2048);
        return generator.generateKeyPair();
    }
```

**Por:**

```java
    /**
     * Par RSA de 2048 bits persistido en disco (env AUTH_RSA_KEY_FILE).
     * Si el archivo existe, se carga; si no, se genera y se guarda.
     * Esto garantiza que los JWT sigan siendo válidos tras reinicios.
     */
    @Bean
    public KeyPair rsaKeyPair() throws Exception {
        String keyFile = System.getenv().getOrDefault("AUTH_RSA_KEY_FILE", "./data/rsa_keys.pem");
        Path path = Path.of(keyFile);
        if (Files.exists(path)) {
            return loadKeyPair(path);
        }
        KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
        generator.initialize(2048);
        KeyPair keyPair = generator.generateKeyPair();
        saveKeyPair(path, keyPair);
        return keyPair;
    }

    private static KeyPair loadKeyPair(Path path) throws Exception {
        String pem = Files.readString(path);
        String privateBlock = extractBlock(pem, "PRIVATE KEY");
        String publicBlock = extractBlock(pem, "PUBLIC KEY");
        KeyFactory factory = KeyFactory.getInstance("RSA");
        PrivateKey privateKey = factory.generatePrivate(
                new PKCS8EncodedKeySpec(Base64.getMimeDecoder().decode(privateBlock)));
        PublicKey publicKey = factory.generatePublic(
                new X509EncodedKeySpec(Base64.getMimeDecoder().decode(publicBlock)));
        return new KeyPair(publicKey, privateKey);
    }

    private static void saveKeyPair(Path path, KeyPair keyPair) throws Exception {
        if (path.getParent() != null) Files.createDirectories(path.getParent());
        String privatePem = "-----BEGIN PRIVATE KEY-----\n"
                + Base64.getMimeEncoder(76, "\n".getBytes()).encodeToString(keyPair.getPrivate().getEncoded())
                + "\n-----END PRIVATE KEY-----\n";
        String publicPem = "-----BEGIN PUBLIC KEY-----\n"
                + Base64.getMimeEncoder(76, "\n".getBytes()).encodeToString(keyPair.getPublic().getEncoded())
                + "\n-----END PUBLIC KEY-----\n";
        Files.writeString(path, privatePem + publicPem);
    }

    private static String extractBlock(String pem, String type) {
        java.util.regex.Matcher m = java.util.regex.Pattern
                .compile("-----BEGIN " + type + "-----([^-]+)-----END " + type + "-----")
                .matcher(pem);
        if (!m.find()) throw new IllegalArgumentException("Bloque " + type + " no encontrado");
        return m.group(1).replaceAll("\\s", "");
    }
```

**Agregar imports** (junto a los existentes, en la parte de imports):

```java
import java.nio.file.Files;
import java.nio.file.Path;
import java.security.KeyFactory;
import java.security.PrivateKey;
import java.security.PublicKey;
import java.security.spec.PKCS8EncodedKeySpec;
import java.security.spec.X509EncodedKeySpec;
import java.util.Base64;
```

## Paso 3 — Volumen y env var en `compose.yaml`

En la sección `volumes:` de `compose.yaml`, añadir:

```yaml
volumes:
  ms-a-data:
  ms-b-data:
  auth-keys:
```

En el servicio `auth-server`, añadir env var y volumen (ajustar el indentation a 4 espacios, igual que el resto del servicio):

```yaml
  auth-server:
    build:
      context: ./AuthServer
      dockerfile: Dockerfile
    image: auth-server:latest
    ports:
      - "9000:9000"
    environment:
      EUREKA_URL: http://eureka:8761/eureka/
      AUTH_ISSUER_URI: http://auth-server:9000
      AUTH_REDIRECT_URI: http://localhost:5500/callback
      AUTH_RSA_KEY_FILE: /app/keys/rsa_keys.pem
    volumes:
      - auth-keys:/app/keys
    depends_on:
      eureka:
        condition: service_healthy
    networks: [microservicios]
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "bash", "-c", "exec 6<>/dev/tcp/127.0.0.1/9000"]
      interval: 10s
      timeout: 5s
      start_period: 30s
      retries: 6
```

> Nota: `Dockerfile` de AuthServer no registra `EXPOSE` extra; los datos viven en `/app/keys` vía volumen. No hace falta tocar el Dockerfile.

## Paso 4 — Verificar

```bash
docker compose build auth-server
docker compose up -d auth-server

# 1) Emitir un token
TOKEN=$(curl -s -X POST http://localhost:9000/oauth2/token \
  -d "grant_type=password&username=user&password=pass123&client_id=frontend&client_secret=frontend-secret&scope=read" \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['access_token'])")

# 2) Reiniciar AuthServer y re-validar el MISMO token
docker compose restart auth-server
sleep 15
curl -s -H "Authorization: Bearer $TOKEN" http://localhost:8083/api/ENTITYA | head -c 200
```

El resultado esperado es `200`/`[]` (no 401). Si responde error, la clave no persistió.

## Paso 5 — Entrega

```bash
git add AuthServer/src/main/java/com/universidad/authserver/config/AuthorizationServerConfig.java compose.yaml
git commit -m "feat(authserver): persistencia de claves RSA en volumen auth-keys"
git push origin main
```

**Entregar a Daniel:** confirmación de que el token sobrevive reinicio + capturas de `docker compose ps` y de la petición con el mismo token (antes y después del restart).
