Contrasté el plan con el código real. Todo lo que el plan afirma está en el repositorio, y las ediciones literales hacen pasar sus propios tests. No encontré nada que bloquee la construcción.

**Qué revisé:**
- **Diagnóstico.** Las citas son exactas:
  - `ops/settings.js:23` (`httpNodeRoot: "/api"`) y `:29` (un único `httpNodeAuth` para todo `/api`).
  - `examples/flows.json:5,13-14,30-31,50`: pestaña «Hefesto · demo local», nodo «GET estado protegido» con `/hefesto/health`, «Respuesta demo» y «HTTP 200».
  - `ops/initialize.sh:3-7`: copia el flujo solo si el volumen está vacío; con datos y sin `flows.json` sale con `exit 1`. Eso respalda el párrafo de «no arranca».
  - `n8n/workflows/caido.json:200` y `:314-318`, y `n8n/README.md:5,19,40,53`.
- **Grafo de `caido.json` (`:241-311`).** Cumple lo que pide el test nuevo:
  - ninguno de los dos `HTTP Request` tiene su salida de error suelta: la de `Salud 1` va a `Wait` y la de `Salud 2` va a `Avisar caída`;
  - la salida `false` de cada `IF` está conectada;
  - no hay ciclos;
  - pasado el `Wait`, el camino llega al correo.

  Tiene sentido que la Tarea 2 no toque nodos ni conexiones.
- **Texto nuevo del correo (Tarea 2).** Pasa `/contenedor \`?app\`?/` y `/404/`, y ya no dice «Coolify». Repasé uno por uno los filtros de minimización y ninguno salta: «contenedor» no activa `\bcontent\b`, no hay URL ni correo literal, y las únicas lecturas son de `Config`, que el test excluye.
- **Tarea 3.**
  - La fila literal contiene `/api/hefesto/health` y un enlace `https://nodered.org/…` que no es de docs.n8n.io, así que pasa `README: endpoints…`.
  - Los párrafos literales cubren `404`, `examples/flows.json`, `GET estado protegido` y «Mientras el servicio esté caído» (la regex usa `i`, así que la mayúscula no molesta).
  - `EXECUTIONS_DATA_MAX_AGE=168` cumple `<=168`.
  - Desaparecen `removeItemsUpToStoredDate` y «sí quedan».
  - El grep de verificación coincide con los literales: `ops/initialize.sh`, «no arranca» y que ya no esté «solo permite consultar».
- **CI.** `.github/workflows/n8n.yml:15-19` cumple todas las comprobaciones del test: orden, sangría, el bloque `with` y el `run:` exacto. Tiene sentido no tocarla.
- **Filtro de tests de la Tarea 2.** `--test-name-pattern="^(kit\.json|caido\.json|CI)"` solo deja fuera los tests `README: …`. Los tests `caido.json: …` que leen el README ya pasan con el README actual.
- **Seguridad.**
  - El nuevo texto del paso 5 corrige una afirmación falsa sobre lo que permite `nodered-api`.
  - No hay secretos, la URL base es `https://REEMPLAZAR` y no hay SSRF: la URL la fija quien instala, en `Config`.
  - La minimización se mantiene (`saveDataErrorExecution: none`).

**Dos detalles de forma que no cambian ningún resultado:**
- En el paso 3 de la Tarea 3, la fila usa rutas relativas (`../examples/flows.json`) y el párrafo de debajo usa rutas desde la raíz (`examples/flows.json`, `ops/initialize.sh`). El test acepta las dos formas, así que no hay que corregirlo.
- El correo rotula la URL base como «Panel:» (`caido.json:200`) y el plan no lo cambia. Es aceptable, porque ya no nombra ningún panel concreto.

CRITICA: SIN_OBJECIONES
