# Evidencia TDD — Slice Endpoint y prueba TDD (Gabi)

## Objetivo del slice

Implementar el endpoint `GET /api/info` siguiendo el ciclo TDD (rojo → verde → refactor) con contrato JSON:

- `application`: `hello-server`
- `purpose`: `observe-server-execution`

## 1. Paso Rojo (test antes de implementar)

Se añadió el test `servesInfo()` en `src/test/java/edu/iesrafaelalberti/dwes/helloserver/HelloControllerTest.java` antes de crear la ruta `/api/info` en `HelloController.java`.

Comando ejecutado:

```powershell
$env:JAVA_HOME = 'C:\Program Files\Eclipse Adoptium\jdk-25.0.4.101-hotspot'
.\mvnw.cmd test
```

Salida relevante (fallo esperado por HTTP 404 al no existir la ruta, no por error de compilación):

```text
MockHttpServletRequest:
      HTTP Method = GET
      Request URI = /api/info
...
MockHttpServletResponse:
           Status = 404
    Error message = No static resource api/info.
...
[ERROR] Failures:
[ERROR]   HelloControllerTest.servesInfo:45 Status expected:<200> but was:<404>
[ERROR] Tests run: 4, Failures: 1, Errors: 0, Skipped: 0
[INFO] BUILD FAILURE
```

## 2. Paso Verde (implementación mínima)

Se añadió el método `info()` anotado con `@GetMapping("/api/info")` en `src/main/java/edu/iesrafaelalberti/dwes/helloserver/HelloController.java` devolviendo `Map.of("application", "hello-server", "purpose", "observe-server-execution")`.

Comando ejecutado:

```powershell
$env:JAVA_HOME = 'C:\Program Files\Eclipse Adoptium\jdk-25.0.4.101-hotspot'
.\mvnw.cmd test
```

Salida relevante:

```text
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

## 3. Refactor y verificación

La implementación usa `Map.of(...)` de forma concisa y consistente con `hello()` y `health()` en `HelloController.java`, sin duplicar lógica ni requerir cambios adicionales.
