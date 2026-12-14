# Equipo DWES UD1 — Práctica cooperativa `hello-server`

Repositorio de entrega de la práctica cooperativa de **UD1 (Introducción al entorno servidor)** sobre **Spring Boot 4.0.5**, **JDK 25** y **Maven Wrapper**. La [descripción completa, criterios y rúbrica](https://github.com/IES-Rafael-Alberti/dwes/blob/main/ud01-introduccion-entorno-servidor/03-ejercicios/03-practica-cooperativa-2026/README.md) sirve de referencia para la evaluación.

## 1. Equipo, integrantes y slices

- **Equipo:** Equipo DWES UD1 (Manuel, Gabi, David y Espinosa)
- **Repositorio:** https://github.com/Gariston/dwes-ud1-hello-server-equipo

| Integrante | Usuario GitHub | Slice o responsabilidad | Evidencia principal |
|---|---|---|---|
| Manuel | `@mamarod428` | HTTP / traza | [`docs/evidencia-http-manuel.md`](docs/evidencia-http-manuel.md) y [`docs/peticiones-http-manuel.http`](docs/peticiones-http-manuel.http) |
| Gabi | `@Gariston` | Endpoint `GET /api/info` y prueba TDD | [`docs/evidencia-tdd-gabi.md`](docs/evidencia-tdd-gabi.md) |
| David | `@David-dev03` | Seguridad y error controlado (404 / 405) | [`docs/evidencia-seguridad-david.md`](docs/evidencia-seguridad-david.md) |
| Espinosa | `@AlejandroEspinosaLeal` | Integración, documentación y entrega | `README.md`, Issue de entrega y release `v1.0.0` |

## 2. Versiones y entorno verificado

- **Java / JDK:** JDK 25 (LTS)
- **Framework:** Spring Boot `4.0.5` (`spring-boot-starter-webmvc`)
- **Construcción y pruebas:** Maven Wrapper (`mvnw` / `mvnw.cmd`) y JUnit 5 + `MockMvc`
- **Rutas expuestas:**
  - `GET /` — respuesta HTML básica
  - `GET /api/hello` — respuesta JSON de saludo
  - `GET /health` — estado del servidor (`{"status":"UP"}`)
  - `GET /api/info` — metadatos de la aplicación (`{"application":"hello-server","purpose":"observe-server-execution"}`)

## 3. Cómo arrancar el proyecto y ejecutar los tests

Requisitos: **JDK 25**, Git y acceso inicial a Maven Central. Desde la raíz del repositorio:

### Windows (PowerShell)

```powershell
# Si tu JDK por defecto no es JDK 25, apunta JAVA_HOME a tu instalación local:
$env:JAVA_HOME = 'C:\ruta\de\instalacion\jdk-25'
$env:Path = "$env:JAVA_HOME\bin;$env:Path"

java -version
.\mvnw.cmd --version
.\mvnw.cmd clean test
.\mvnw.cmd spring-boot:run
```

### Linux / macOS

```bash
java -version
./mvnw --version
./mvnw clean test
./mvnw spring-boot:run
```

Una vez iniciado en `http://localhost:8080`, puedes lanzar peticiones desde [`docs/peticiones-http-manuel.http`](docs/peticiones-http-manuel.http) o con `curl`:

```bash
curl -i http://localhost:8080/api/info
curl -i http://localhost:8080/api/hello
curl -i http://localhost:8080/health
```

## 4. Resultado de las pruebas y evidencias

Ejecución verificada desde cero con `.\mvnw.cmd clean test` (JDK 25):

```text
[INFO] Running edu.iesrafaelalberti.dwes.helloserver.HelloControllerTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

Casos verificados en [`HelloControllerTest.java`](src/test/java/edu/iesrafaelalberti/dwes/helloserver/HelloControllerTest.java):

1. `servesGeneratedHtml()` — `GET /` responde `200 OK` con HTML (`Hola desde el servidor`).
2. `servesJson()` — `GET /api/hello` responde `200 OK` con JSON de saludo.
3. `reportsHealth()` — `GET /health` responde `200 OK` con `{"status":"UP"}`.
4. `servesInfo()` — `GET /api/info` responde `200 OK` con `application: hello-server` y `purpose: observe-server-execution`.
5. `returnsNotFoundForUnknownRoute()` — `GET /api/no-existe` responde `404 Not Found`.
6. `returnsMethodNotAllowedForPostOnInfo()` — `POST /api/info` responde `405 Method Not Allowed` con cabecera `Allow: GET`.

### Enlaces a evidencias en `docs/`

- **Slice HTTP / traza (Manuel):** [`docs/evidencia-http-manuel.md`](docs/evidencia-http-manuel.md)
- **Colección HTTP reproducible (Manuel):** [`docs/peticiones-http-manuel.http`](docs/peticiones-http-manuel.http)
- **Slice Endpoint y TDD (Gabi):** [`docs/evidencia-tdd-gabi.md`](docs/evidencia-tdd-gabi.md)
- **Slice Seguridad y error controlado (David):** [`docs/evidencia-seguridad-david.md`](docs/evidencia-seguridad-david.md)

## 5. Revisión de seguridad e higiene

- Las trazas HTTP están sanitizadas: no contienen cookies, tokens ni cabeceras `Authorization` reales (en caso de aparecer, se redactan como `<REDACTED>`).
- `.gitignore` excluye `.env`, `.env.*`, `*.log`, `target/` y configuraciones locales de IDE (`.idea/`, `.vscode/`).
- No se han versionado credenciales, datos personales ni rutas personales del sistema de archivos.

## 6. Declaración de uso de IA (normativa UD1)

Conforme a las normas de la práctica cooperativa de UD1:

- **Declaración:** Se recuerda que la normativa de UD1 restringe el uso de IA generativa para resolver o redactar esta actividad. El equipo ha revisado, ejecutado y verificado personalmente el código, las pruebas automatizadas (`6/6` en verde), las trazas HTTP y la documentación entregada, asumiendo la autoría y comprensión completa de cada slice para su defensa oral. *(Revisar y ajustar esta cláusula si el docente requiere una declaración específica adicional antes de la entrega en Moodle.)*

## 7. Alcance del starter

Incluye Spring Boot 4.0.5, JDK 25, Maven Wrapper, `HelloController` con rutas `GET` (`/` HTML, `/api/hello`, `/health`, `/api/info`) y 6 pruebas automatizadas con `MockMvc`. CRUD, persistencia, OpenAPI y autenticación/roles quedan fuera del alcance de este ejercicio de UD1.
