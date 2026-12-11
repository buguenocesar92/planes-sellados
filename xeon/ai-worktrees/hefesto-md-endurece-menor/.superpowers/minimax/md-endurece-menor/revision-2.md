No encontré problemas: el cambio cumple el plan en las tres tareas y no hay ítems pendientes de la revisión anterior, que había aprobado.

**Tarea 1: `projectForClient`.** `packages/hefesto-astro-ui/src/project.ts:9-23` arma el conjunto de campos permitidos a partir del manifiesto, sin los que tienen `security.encrypt`. Copia solo esas claves a un objeto nuevo, así que no modifica `record` y descarta cualquier clave que no esté en el manifiesto. La firma coincide con el contrato y la función se exporta desde `src/index.ts:11`. El test `test/project.test.ts` es el del plan, solo con otro formato, y usa `golden` desde `./fixtures`. Comprueba de verdad lo pedido: que desaparecen el campo cifrado y las claves ajenas (`es_admin`, `password_hash`), que se conservan los campos permitidos, que el registro original no cambia y que todos los campos `encrypt` quedan fuera, exigiendo que haya al menos uno. Según `verificacion.txt`, primero falló como se esperaba (`projectForClient is not a function`) y después pasó, con 72 de 72 tests y `tsc --noEmit` en salida 0. `HefestoDetail.tsx` no se tocó.

**Tarea 2: README.** `packages/hefesto-astro-ui/README.md:73-75` dice que «Dato protegido» es solo visual, que montado con `client:*` Astro manda el registro completo en el HTML, y que hay que proyectarlo con `projectForClient(schema, record)` en el servidor. El `grep` encuentra la línea.

**Tarea 3: workflows.**
- Los tres `actions/checkout` tienen `persist-credentials: false`: `esquemas-ui.yml:34-36` y `motor-declarativo.yml:52-54` y `100-102`.
- Los dos `npm ci` ahora llevan `--ignore-scripts --no-audit --no-fund`: `esquemas-ui.yml:46` y `motor-declarativo.yml:77`.
- No se tocó ningún otro step. El `npm audit --audit-level=high` explícito sigue en `motor-declarativo.yml:92`, así que `--no-audit` no deja de auditar las dependencias.
- Las verificaciones locales corrieron con las mismas opciones del workflow y pasaron: el compilador de `schemas` con 94 de 94 tests y el chequeo de que los manifiestos no cambiaron, astro-ui con 72 de 72 y mobile-ui con 113 de 113. No hizo falta escribir `bloqueo.md`.

**Tarea final y alcance.** Están registrados la suite y la comprobación de tipos, más `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`, que sin hallazgos. Este último también se pasó directamente sobre `project.ts`, porque sin eso no revisa todos los archivos del diff. Hay tres commits en español, uno por tarea, sin atribución a IA y sin push. No hay archivos fuera de alcance ni `node_modules` en el diff, ni secretos o fallas de inyección, IDOR o SSRF en lo que cambió.

Un detalle que no bloquea: los comentarios de los workflows afirman que «el único paquete con script es fsevents» y que el lock de `schemas` no trae `hasInstallScript`. No revisé los `package-lock.json` para comprobarlo. Lo que sí está probado es que las tres instalaciones con `--ignore-scripts` pasaron sus tests.

VEREDICTO: APROBADO
