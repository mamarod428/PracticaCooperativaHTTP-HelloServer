# Pasos de Git y entrega

Los cambios están en el árbol de trabajo, sin confirmar. No se ha hecho ningún
commit ni push. Ejecuta estos comandos desde la raíz del repositorio, en el
repositorio de entrega indicado en el README. Su visibilidad se comprobó como
pública el 14-12-2026; no subas credenciales ni información que no deba publicarse.

## 1. Añadir el repositorio de entrega sin cambiar `origin`

```bash
git remote add entrega https://github.com/mamarod428/PracticaCooperativaHTTP-HelloServer.git
git remote -v
git ls-remote --heads entrega
git ls-remote --tags entrega
```

`origin` se conserva apuntando a la plantilla. Si `entrega` ya existe, no
vuelvas a añadirlo: comprueba `git remote get-url entrega` y continúa solo si
coincide exactamente con la URL anterior. Si el repositorio remoto muestra
alguna referencia, no uses el flujo de repositorio vacío: comprueba que
`entrega/main` parte de la misma línea base de la plantilla. Si no puedes
confirmarlo, detente y no publiques ni fuerces cambios.

El repositorio estaba vacío al revisar esta guía. Si sigue vacío y `main` local
contiene únicamente el commit inicial de la plantilla, comprueba la operación
y publícalo como base:

```bash
git push --dry-run entrega main:main
git push -u entrega main:main
git switch -c slice-tdd entrega/main
```

Si ya existe `entrega/main` y corresponde a la misma línea base de la plantilla,
actualiza las referencias y crea la rama desde esa base:

```bash
git fetch entrega
git switch -c slice-tdd entrega/main
```

## 2. Commit rojo (solo el test y su evidencia)

El árbol de este commit tiene la prueba y no la ruta. Es el estado rojo real.

```bash
git add src/test/java/edu/iesrafaelalberti/dwes/helloserver/HelloControllerTest.java docs/red.txt
git commit -m "test: exigir contrato de GET /api/info (rojo)"
```

## 3. Commit verde (implementación mínima)

```bash
git add src/main/java/edu/iesrafaelalberti/dwes/helloserver/HelloController.java docs/green.txt docs/http-trace.txt docs/peticiones.http
git commit -m "feat: implementar GET /api/info con el contrato probado (verde)"
```

## 4. Documentación

```bash
git add README.md docs/issue-entrega.md docs/pasos-entrega.md
git commit -m "docs: documentar la entrega y los pasos de reproducción"
```

## 5. Comprobar antes de subir

```bash
.\mvnw.cmd test      # Windows PowerShell: 4 pruebas, 0 fallos
git log --oneline
git status
```

`target/` no debe aparecer: ya está en `.gitignore`.

## 6. Publicar la rama

```bash
git push -u entrega slice-tdd
```

Después abre la pull request de `slice-tdd` contra `main` y solicita la revisión
acordada con el docente para la entrega individual.

Tras integrar la pull request, etiqueta el `main` actualizado:

```bash
git fetch entrega
git switch main
git merge --ff-only entrega/main
git tag -a ud1-entrega -m "Entrega UD1 - Hello Server"
git push entrega ud1-entrega
```

## 7. Issue de entrega

1. Abre un issue con la plantilla «Entrega UD1».
2. Pega el contenido de `docs/issue-entrega.md` y confirma que la declaración
   de IA y las casillas reflejan lo ocurrido.
3. Enlaza el issue y el tag en el README (sección 8).
4. Cierra el issue solo cuando cada casilla esté demostrada.

## 8. Declaración de uso de IA

La actividad prohíbe la IA generativa para resolver o redactar. Como se ha
utilizado asistencia de IA para revisar y actualizar documentación, confirma
con el docente cómo declararlo antes de entregar; no afirmes que no hubo uso.

Entrega individualmente en Moodle el enlace al repositorio.
