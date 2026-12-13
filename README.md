# Práctica cooperativa UD1 — Hello Server

Flujo mínimo de servidor: mensaje HTTP, endpoint, ciclo TDD, entorno reproducible
y una medida de seguridad relacionada con la respuesta.

Descripción completa y rúbrica:
[ud01 / 03-practica-cooperativa-2026](https://github.com/IES-Rafael-Alberti/dwes/blob/main/ud01-introduccion-entorno-servidor/03-ejercicios/03-practica-cooperativa-2026/README.md).

## 1. Equipo y reparto

- Equipo: Individual (autorizado por el docente; `mamarod428`)
- Repositorio de entrega: [PracticaCooperativaHTTP-HelloServer](https://github.com/mamarod428/PracticaCooperativaHTTP-HelloServer)

| Integrante | Usuario GitHub | Slice o responsabilidad |
|---|---|---|
| Manuel Amado Rodríguez | `@mamarod428` | Slice HTTP, endpoint y TDD (`/api/info`), seguridad/error controlado y documentación |

## 2. Entorno y línea base

| Componente | Versión |
|---|---|
| Java | OpenJDK 26.0.1 (compilación release 25) |
| Maven Wrapper | 3.9.11 |
| Spring Boot | 4.0.5 |
| Git | 2.56.0 |

```bash
java -version
./mvnw --version
./mvnw test
```

Resultado de partida: `Tests run: 3, Failures: 0, Errors: 0` y `BUILD SUCCESS`.
En Windows se usa `mvnw.cmd`.

## 3. Slice HTTP

Servidor activo con `./mvnw spring-boot:run` en `http://localhost:8080`.
Traza completa y recortada en [docs/http-trace.txt](docs/http-trace.txt).
Colección de peticiones para el cliente REST en
[docs/peticiones.http](docs/peticiones.http).

| Petición | Estado | `Content-Type` | Método Java |
|---|---:|---|---|
| `GET /` | 200 | `text/html;charset=UTF-8` | `HelloController.home()` |
| `GET /api/hello` | 200 | `application/json` | `HelloController.hello()` |
| `GET /health` | 200 | `application/json` | `HelloController.health()` |
| `GET /api/info` | 200 | `application/json` | `HelloController.info()` |
| `GET /no-existe` | 404 | `application/json` | — (error del contenedor) |

```http
> GET /api/info HTTP/1.1
> Host: localhost:8080
> Accept: */*

< HTTP/1.1 200
< Content-Type: application/json
< Content-Length: 67

{"application":"hello-server","purpose":"observe-server-execution"}
```

- **Método:** `GET` pide una representación sin cambiar el estado del servidor.
- **Ruta:** `/api/info` identifica el recurso dentro del servidor.
- **Estado:** `200` indica que la petición se atendió con éxito.
- **Cabeceras:** metadatos de la respuesta. `Content-Type` dice cómo leer el
  cuerpo; `Content-Length` dice cuántos bytes tiene.
- **Cuerpo:** el JSON con el contrato del endpoint.

`/` y `/api/hello` comparten controlador y cambian de representación porque
`home()` declara `produces = MediaType.TEXT_HTML_VALUE`, así que Spring envía el
texto como HTML. `hello()` e `info()` devuelven un `Map`, y el conversor de
mensajes escribe JSON y añade `application/json`.

## 4. Slice endpoint y TDD

Contrato probado en `HelloControllerTest.servesInfo()`: estado `200`,
`Content-Type` compatible con `application/json`, `application` igual a
`hello-server` y `purpose` igual a `observe-server-execution`.

1. **Rojo** — primero el test, sin la ruta:
   [docs/red.txt](docs/red.txt). Falla con
   `AssertionError: Status expected:<200> but was:<404>`. Compila, así que el
   fallo es de contrato y no de compilación.
2. **Verde** — cambio mínimo en `HelloController`:
   [docs/green.txt](docs/green.txt). `Tests run: 4, Failures: 0, Errors: 0`,
   `BUILD SUCCESS`.

Cambio mínimo aplicado:

```java
@GetMapping("/api/info")
Map<String, String> info() {
    return Map.of(
            "application", "hello-server",
            "purpose", "observe-server-execution");
}
```

No se añadieron dependencias, capas, base de datos ni configuración.

## 5. Slice seguridad/error

Ruta inexistente:

```http
### GET /no-existe
< HTTP/1.1 404
< Content-Type: application/json

{"timestamp":"2026-12-13T22:27:32.113Z","status":404,"error":"Not Found","path":"/no-existe"}
```

Medida justificada: la respuesta de error es **corta y genérica**. No incluye la
traza de la excepción, nombres de clases internas, rutas del sistema de ficheros
ni la versión exacta del framework. Por eso un cliente que sondea rutas no
obtiene información útil para preparar un ataque. La misma regla se aplica al
resto de la traza: no se versionan cookies, tokens, cabecera `Authorization` ni
rutas locales.

`OPTIONS /api/info` responde `Allow: GET,HEAD,OPTIONS`. Es información mínima y
esperada del protocolo: dice qué métodos acepta la ruta, no cómo está
implementada.

Alcance: este starter no implementa autenticación, roles ni una API REST
completa. Solo expone rutas de lectura sin datos sensibles.

## 6. Recorrido de una petición

```text
cliente (cURL) -> Tomcat embebido -> DispatcherServlet -> HelloController.info()
              -> conversor JSON (Jackson) -> bytes -> respuesta HTTP
```

1. cURL abre una conexión TCP y escribe la petición como texto HTTP.
2. Tomcat, dentro de la misma JVM, acepta la conexión en un hilo y analiza el
   mensaje.
3. `DispatcherServlet` busca qué método atiende `GET /api/info`.
4. `info()` ejecuta código Java y devuelve un `Map<String, String>`.
5. El conversor de mensajes (Jackson) transforma el `Map` en texto JSON y fija
   `Content-Type`. Spring calcula `Content-Length`.
6. Tomcat envía los bytes por el socket. El cliente recibe texto, nunca un
   objeto Java: la serialización es el paso que convierte memoria del servidor
   en una representación que cualquier cliente puede leer.

## 7. Comandos de reproducción

```bash
./mvnw test                 # 4 pruebas verdes
./mvnw spring-boot:run      # servidor en el puerto 8080
curl --include http://localhost:8080/api/info
curl --include http://localhost:8080/no-existe
```

También puedes abrir [docs/peticiones.http](docs/peticiones.http) en el cliente
REST del editor o importarlo en Insomnia o Postman.

## 8. Entrega

- [x] Línea base comprobada (3 pruebas verdes antes del cambio).
- [x] Test de `/api/info` escrito antes del código y evidencia del rojo.
- [x] Cambio mínimo y 4 pruebas verdes.
- [x] Traza HTTP textual y sanitizada en `docs/http-trace.txt`.
- [x] Error controlado documentado (`404`).
- [x] Colección de peticiones del cliente REST en `docs/peticiones.http`.
- [x] `README` con datos definitivos del equipo.
- [x] Commits, tag y release: [ud1-entrega](https://github.com/mamarod428/PracticaCooperativaHTTP-HelloServer/releases/tag/ud1-entrega).
- [x] Issue de entrega: [#2](https://github.com/mamarod428/PracticaCooperativaHTTP-HelloServer/issues/2).
- [x] Declaración de uso de IA revisada conforme a la normativa y reflejada en el issue.

Declaración de uso de IA: He utilizado asistencia de IA para revisar el proyecto y actualizar documentación, enlaces e instrucciones de entrega. Durante esta revisión, la IA ejecutó la suite Maven (4 pruebas, 0 fallos).

Guía de Git y entrega paso a paso: [docs/pasos-entrega.md](docs/pasos-entrega.md).
