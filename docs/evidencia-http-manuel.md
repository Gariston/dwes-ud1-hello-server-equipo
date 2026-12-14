# Slice HTTP / traza — Manuel

## Entorno y reproducción

La aplicación se ejecutó localmente con Spring Boot 4.0.5, JDK 25.0.5.1,
Maven Wrapper y cURL 8.23.0. La suite del repositorio pasó: 4 tests, 0 fallos.

Desde la raíz del repositorio, en PowerShell:

```powershell
# Sustituye la ruta por la instalación local de JDK 25.
$env:JAVA_HOME = 'C:\ruta\de\instalacion\jdk-25'
$env:Path = "$env:JAVA_HOME\bin;$env:Path"
java -version
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
```

La prueba ejecutada con JDK 25 terminó con `Tests run: 4, Failures: 0,
Errors: 0` y `BUILD SUCCESS`. El servidor se inicia en el puerto 8080.

Deja esa terminal abierta. En una segunda terminal, desde cualquier carpeta:

```powershell
curl.exe -i -v http://localhost:8080/api/info
curl.exe -i -v http://localhost:8080/api/hello
```

`-v` muestra la petición enviada y los encabezados de respuesta; `-i` incluye
los encabezados de respuesta junto al cuerpo. Las trazas siguientes son de
peticiones reales a la aplicación local. Se han omitido las líneas de conexión
y progreso de cURL para facilitar su lectura. Como `-v` escribe el detalle
HTTP por stderr y `-i` imprime los encabezados junto al cuerpo por stdout, al
combinar ambos flujos algunas cabeceras aparecen dos veces en la terminal; aquí
se muestra cada una una sola vez.

## Cliente, servidor, petición y respuesta

- **Cliente:** `curl.exe`, que inicia la comunicación y muestra los bytes HTTP.
- **Servidor:** la aplicación Spring Boot, atendida por Tomcat embebido en
  `localhost:8080`.
- **Petición:** método, destino, versión HTTP y encabezados que el cliente envía.
- **Respuesta:** estado, encabezados y cuerpo que el servidor devuelve.

## Traza 1 — `GET /api/info`

Petición capturada:

```http
> GET /api/info HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.23.0
> Accept: */*
>
```

Respuesta capturada:

```http
< HTTP/1.1 200
< Content-Type: application/json
< Content-Length: 67
< Date: Mon, 14 Dec 2026 13:16:44 GMT
<
{"application":"hello-server","purpose":"observe-server-execution"}
```

Interpretación:

- `GET` solicita una representación; no pide modificar el recurso.
- `/api/info` es el destino dentro del servidor. `HTTP/1.1` es la versión del
  protocolo usada en la petición.
- `Host` identifica el host y puerto de destino. `User-Agent` identifica el
  cliente. `Accept: */*` indica que cURL acepta cualquier tipo de respuesta.
- El estado `200` indica que la petición se atendió correctamente. La línea
  capturada no incluye texto de razón después del código.
- `Content-Type` indica que el cuerpo es JSON; `Content-Length: 67` indica su
  tamaño en bytes. `Date` indica cuándo se generó la respuesta.
- El cuerpo JSON informa el nombre de la aplicación y el propósito del
  endpoint.

## Traza 2 — `GET /api/hello`

Petición capturada:

```http
> GET /api/hello HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.23.0
> Accept: */*
>
```

Respuesta capturada:

```http
< HTTP/1.1 200
< Content-Type: application/json
< Content-Length: 36
< Date: Mon, 14 Dec 2026 13:16:46 GMT
<
{"message":"Hola desde el servidor"}
```

Interpretación:

- El método es `GET`, el destino es `/api/hello` y la petición usa HTTP/1.1.
- `Host`, `User-Agent` y `Accept` tienen el mismo significado que en la primera
  traza.
- `200` indica éxito; `Content-Type` identifica JSON y `Content-Length: 36`
  expresa el tamaño del cuerpo en bytes.
- El cuerpo contiene el mensaje de saludo que devuelve el endpoint.

## Sanitización

En estas peticiones no se enviaron cookies, tokens ni cabeceras
`Authorization`; por eso no hay valores de ese tipo en las trazas. Si se
capturan en otra prueba, se debe conservar el nombre de la cabecera y sustituir
su valor por `<REDACTED>`. No se incluyen credenciales ni rutas locales del
equipo.

