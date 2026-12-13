# Issue de entrega UD1 — texto para copiar en GitHub

Abre un issue con la plantilla «Entrega UD1» y pega este contenido. Revisa los
enlaces y las casillas antes de publicarlo. Conserva `<REDACTED>` como texto de
redacción; nunca lo sustituyas por credenciales reales.

---

## Integrantes y slices

- `@mamarod428` — trabajo individual autorizado por el docente: slice HTTP, endpoint y TDD (`/api/info`), seguridad/error y documentación.

## Evidencias

- [x] README con integrantes, slices, versiones y comandos.
- [x] Traza HTTP sanitizada con método, destino, estado, cabeceras y cuerpo
      (`docs/http-trace.txt`).
- [x] Endpoint implementado y probado desde un cliente HTTP
      (`docs/peticiones.http`).
- [x] Evidencia TDD: `docs/red.txt` (falla con `404`, compila) y `docs/green.txt`
      (4 pruebas verdes).
- [x] Error o límite observado y medida de seguridad justificada (`404` sin traza
      interna).
- [x] Todas las pruebas pasan desde Maven Wrapper (`./mvnw test` → `Tests run: 4,
      Failures: 0, Errors: 0`).
- [X] La persona responsable está preparada para defender su trabajo individual.
- [X] Declaración de uso de IA según la normativa de UD1.

Declaración de uso de IA: He utilizado asistencia de IA para revisar el proyecto
y actualizar documentación, enlaces e instrucciones de entrega. Durante esta
revisión, la IA ejecutó la suite Maven (4 pruebas, 0 fallos).

## Enlaces

- Repositorio: https://github.com/mamarod428/PracticaCooperativaHTTP-HelloServer
- Issue de entrega: https://github.com/mamarod428/PracticaCooperativaHTTP-HelloServer/issues/2
- Release: https://github.com/mamarod428/PracticaCooperativaHTTP-HelloServer/releases/tag/ud1-entrega
- Colección o instrucciones del cliente HTTP: `docs/peticiones.http`

## Revisión de seguridad

- [x] Cookies, tokens y `Authorization` están redactados como `<REDACTED>`.
      No hay ninguno en las evidencias.
- [x] No hay credenciales, rutas personales ni datos personales en las evidencias HTTP.
