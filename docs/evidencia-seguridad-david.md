# Evidencia de Seguridad y Error Controlado — David

## 1. Alcance real del servidor

El proyecto parte del starter cooperativo de UD1 con **Spring Boot 4.0.5** (`spring-boot-starter-webmvc`), **JDK 25** y **Maven Wrapper**. Actualmente `HelloController.java` expone únicamente cuatro rutas de lectura (`GET`):

- `GET /` (respuesta HTML básica)
- `GET /api/hello` (respuesta JSON de saludo)
- `GET /health` (estado `UP` en JSON)
- `GET /api/info` (metadatos básicos de la aplicación en JSON)

**Límites explícitos del alcance:** el servidor **no implementa autenticación, gestión de sesiones, roles/autorización, persistencia en base de datos ni una API REST completa** (tampoco incluye `spring-boot-starter-security`). El objetivo de este slice es demostrar cómo el servidor acota y responde de forma controlada ante peticiones fuera de contrato sin filtrar detalles internos, justificar las medidas de seguridad HTTP asociadas a la respuesta y a las trazas, y verificar la higiene del repositorio.

---

## 2. Entorno y reproducción

Para reproducir las pruebas desde la raíz del repositorio en Windows PowerShell (sustituyendo la ruta por la instalación local de JDK 25, sin incluir rutas personales en el repositorio):

```powershell
$env:JAVA_HOME = 'C:\ruta\de\instalacion\jdk-25'
$env:Path = "$env:JAVA_HOME\bin;$env:Path"
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
```

Con el servidor escuchando en `localhost:8080`, desde una segunda terminal se lanzan las peticiones de comprobación con `curl.exe`:

```powershell
curl.exe -i -v http://localhost:8080/api/no-existe
curl.exe -i -v -X POST http://localhost:8080/api/info
```

---

## 3. Errores y límites controlados observados

### Caso A — Ruta inexistente (`GET /api/no-existe` -> `404 Not Found`)

Petición enviada:

```http
> GET /api/no-existe HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.23.0
> Accept: */*
>
```

Respuesta recibida del servidor:

```http
< HTTP/1.1 404
< Content-Type: application/json
< Transfer-Encoding: chunked
< Date: Mon, 14 Dec 2026 16:30:29 GMT
<
{"timestamp":"2026-12-14T16:30:29.945Z","status":404,"error":"Not Found","path":"/api/no-existe"}
```

**Análisis de la respuesta:**
- **Código de estado (`404`):** informa correctamente al cliente de que el recurso `/api/no-existe` no existe en el servidor.
- **Cabeceras:** `Content-Type: application/json` indica formato estructurado; `Transfer-Encoding: chunked` y `Date` completan los metadatos HTTP estándar sin exponer cabeceras con versiones internas del servidor.
- **Cuerpo controlado:** devuelve únicamente cuatro campos neutros (`timestamp`, `status`, `error`, `path`). No expone *stacktraces* de Java, nombres de clases internas, estructura de paquetes (`edu.iesrafaelalberti...`) ni rutas del sistema de archivos del servidor.

### Caso B — Método HTTP no permitido (`POST /api/info` -> `405 Method Not Allowed`)

Petición enviada:

```http
> POST /api/info HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.23.0
> Accept: */*
>
```

Respuesta recibida del servidor:

```http
< HTTP/1.1 405
< Allow: GET
< Content-Type: application/json
< Transfer-Encoding: chunked
< Date: Mon, 14 Dec 2026 16:30:30 GMT
<
{"timestamp":"2026-12-14T16:30:30.025Z","status":405,"error":"Method Not Allowed","path":"/api/info"}
```

**Análisis del límite controlado:**
- **Código de estado (`405`) y cabecera `Allow: GET`:** el recurso `/api/info` sí existe, pero solo admite lecturas (`@GetMapping`). Conforme al estándar HTTP (RFC 9110, sección 15.5.6), el servidor rechaza la operación `POST` con `405` e incluye obligatoriamente la cabecera `Allow: GET` para declarar de forma explícita qué método está permitido.
- **Separación entre diagnóstico interno y respuesta pública:** en la consola interna del servidor, `DefaultHandlerExceptionResolver` registra un aviso con la excepción `org.springframework.web.HttpRequestMethodNotSupportedException`, pero dicha excepción **no se filtra al cliente** en el cuerpo JSON devuelto.

### Verificación automatizada en `HelloControllerTest.java`

Se añadieron dos pruebas con `MockMvc` en `src/test/java/edu/iesrafaelalberti/dwes/helloserver/HelloControllerTest.java` respetando las 4 pruebas existentes:

- `returnsNotFoundForUnknownRoute()`: verifica que `GET /api/no-existe` responde con estado HTTP `404`.
- `returnsMethodNotAllowedForPostOnInfo()`: verifica que `POST /api/info` responde con estado HTTP `405` y cabecera `Allow: GET`.

Resultado de `.\mvnw.cmd test`:

```text
[INFO] Running edu.iesrafaelalberti.dwes.helloserver.HelloControllerTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

---

## 4. Justificación de medidas de seguridad HTTP

### 4.1. Medidas ya aplicadas en la respuesta y en el diseño del endpoint

1. **Ocultación de trazas internas y detalles del motor en errores (*Prevención de Information Disclosure*):**
   - **Qué ocurre:** Spring Boot configura por defecto `BasicErrorController` con `server.error.include-stacktrace=never` y `server.error.include-exception=false`. Además, Tomcat embebido omite la cabecera `Server` (no anuncia `Apache-Tomcat/11.0.20`).
   - **Por qué es una medida de seguridad:** evita revelar versiones exactas de librerías, nombres de clases internas, rutas locales o trazas de pila que facilitarían el reconocimiento técnico (*fingerprinting*, CWE-209) por parte de un atacante.

2. **Restricción explícita de verbos HTTP (`@GetMapping` + `405` con `Allow: GET`):**
   - **Qué ocurre:** en lugar de usar mapeos genéricos (`@RequestMapping` sin método) que aceptarían `POST`, `PUT` o `DELETE` accidentalmente, cada ruta declara `@GetMapping`.
   - **Por qué es una medida de seguridad:** reduce la superficie de exposición al mínimo necesario (solo lectura) y garantiza un rechazo temprano y determinista ante métodos no previstos.

### 4.2. Medidas aplicadas a las trazas y aplicables en una evolución del servicio

3. **Sanitización de cabeceras sensibles en trazas y documentación (`<REDACTED>`):**
   - En las peticiones capturadas sobre este starter no se envían credenciales porque el servicio es público y sin estado.
   - Como norma de seguridad en trazas HTTP, colecciones de cliente o registros compartidos, cualquier cabecera de autenticación o sesión debe conservar el nombre de la cabecera pero sustituir su valor secreto por `<REDACTED>`:
     ```http
     Authorization: <REDACTED>
     Cookie: <REDACTED>
     Set-Cookie: <REDACTED>
     ```
   - Del mismo modo, se eliminan rutas personales del sistema operativo (como directorios de usuario) en toda la documentación del repositorio.

4. **Cabeceras de endurecimiento HTTP (*Hardening Headers*) aplicables al pasar a producción:**
   - Dado que el starter solo incluye `spring-boot-starter-webmvc` (y no `spring-boot-starter-security`), las respuestas actuales no añaden cabeceras defensivas adicionales. En un despliegue real que sirva HTML (`GET /`) y JSON (`/api/*`) sería recomendable incorporar (mediante filtro web, Spring Security o proxy inverso):
     - `X-Content-Type-Options: nosniff` para impedir que el navegador reinterprete el `Content-Type` (*MIME sniffing*).
     - `Content-Security-Policy` y `X-Frame-Options: DENY` para mitigar inyección de scripts y *clickjacking* en vistas HTML.
     - `Strict-Transport-Security` (HSTS) junto con cifrado TLS/HTTPS para proteger el tráfico en tránsito.

---

## 5. Verificación explícita de `.gitignore` y del repositorio

Se ha auditado el archivo `.gitignore` en la raíz del proyecto y el estado de los archivos rastreados por Git.

### Reglas verificadas en `.gitignore`

| Patrón en `.gitignore` | Propósito de seguridad / higiene |
|---|---|
| `.env` y `.env.*` (con `!.env.example`) | Evita versionar variables de entorno reales, claves, tokens o credenciales locales, permitiendo únicamente plantillas vacías de ejemplo. |
| `*.log` | Impide subir volcados de logs locales que pudieran contener trazas internas, direcciones IP, cabeceras HTTP o rutas de usuario. |
| `target/` | Excluye artefactos compilados y reportes temporales de Maven/Surefire. |
| `.idea/`, `.vscode/`, `*.iml` | Evita filtrar configuraciones locales del IDE que suelen incluir rutas absolutas del equipo de cada integrante. |
| `.DS_Store`, `Thumbs.db` | Evita subir metadatos generados por el sistema operativo. |

### Comprobaciones realizadas sobre el repositorio

Se ejecutaron las siguientes verificaciones con Git en la raíz del proyecto:

```powershell
git check-ignore -v .env .env.local test.log target/ .vscode/ .idea/
git status --ignored
git ls-files
```

Resultado confirmado:
1. `git check-ignore -v` confirma que `.env`, `.env.local` y `*.log` quedan bloqueados por las líneas 7, 8 y 10 de `.gitignore`.
2. `git ls-files` lista únicamente el código fuente Java del starter, `pom.xml`, Maven Wrapper, plantillas de `.github/`, `.gitignore`, `README.md`, `NOTICE.md` y la carpeta `docs/`.
3. **Confirmación explícita:** no existen archivos `.env`, cookies reales, tokens, cabeceras `Authorization` sin sanitizar, contraseñas, claves privadas ni rutas personales versionadas en el árbol de trabajo ni en el historial del repositorio.
