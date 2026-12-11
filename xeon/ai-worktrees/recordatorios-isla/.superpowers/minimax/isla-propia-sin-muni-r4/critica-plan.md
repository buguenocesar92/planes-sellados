Contrasté el plan con `docker-compose.prod.yml`, `README-despliegue.md:58-70`, `imagen.yml`, los tres tests que la Tarea 3 edita, `HigieneDeDespliegueTest.php`, `tests/Pest.php`, `.gitignore` y `verificar.sh`, además de `revision-1.md` y `respuesta-revision-1.md` de la r3. No encontré nada que bloquee la ejecución.

**Lo que confirmé en el código:**
- **Compose:** `environment:` de `app` (`:45-62`) y de `worker` (`:90-103`) son listas. Hoy no tienen `DB_ROOT_PASSWORD`, así que el caso de `:125` reescrito falla antes del cambio. En Compose, `environment` pisa a `env_file`, y `- DB_ROOT_PASSWORD=` deja la variable vacía. La regex multilínea del test y el `grep` de 4d cuadran con la forma pedida: comentario encima y `- DB_ROOT_PASSWORD=` como último elemento.
- **README:** `README-despliegue.md:67` termina en ``…`sistema` por omisión (el respaldo del host usa esos nombres) |``, `:68` está en blanco y `:69` empieza con «Y las de la aplicación». La cadena exacta del test calza con la inserción pedida.
- **Candado municipal:** `SinInfraestructuraMunicipalTest.php:37` ya excluye todo `vendor` por nombre, así que quitar `public/vendor` (`:41`) es inocuo. `getPathname()` devuelve `base_path().'/package-lock.json'`, por lo que el caso (a) da rojo con la exclusión de `:39` y verde sin ella. El patrón `Muni\` del paso 0 queda bien escapado: `"Muni\\"` dentro de `bash -c` llega como `Muni\`.
- **imagen.yml:** `:34` es `actions/checkout@v4`, y `:41`, `:44` y `:55` ya están fijados por SHA. `ci.yml` usa `@v7` en sus cuatro checkouts, lo que respalda la elección de v7. El job se llama `construir`. Ningún test existente choca con el comentario `# v7` ni con `persist-credentials: false`.
- **Infraestructura de la verificación:** `.superpowers/` está en `.gitignore:61`, así que `rojo.txt`, `verde4b.txt` y `reporte.md` no ensucian el `git status` de los pasos 1 y final. `verificar.sh:175` corre el comando con `bash -c`, así que `set -o pipefail` sirve en 4b. `tests/Pest.php:16-18` no aplica `RefreshDatabase`.
- **Rojo del paso 2:** los cinco casos nuevos fallan contra el árbol actual. La lógica `if …; then false; else true; fi` da el código distinto de cero que exige `--rojo` solo cuando los cinco aparecen como FAILED.

**Observaciones que no bloquean** (mejoras opcionales; no justifican una r5):
1. **«toda acción de imagen.yml está fijada por commit» puede pasar sin probar nada:** si ningún paso tiene `uses`, el bucle no comprueba nada y el test pasa. Mejora: agregar `expect(count($conUses))->toBeGreaterThanOrEqual(4)`. Hoy lo compensan los otros tests, que exigen `build-push-action` y `login-action`.
2. **Caso (b) de `package-lock.json`:** si `file_get_contents` devolviera `''`, el bucle pasaría sin buscar nada. Mejora: agregar `expect($contenido)->toContain('"lockfileVersion"')`. En la práctica el caso (a) ya garantiza que el archivo existe.
3. **Paso 6:** el plan pide tres líneas en `reporte.md`, pero el `grep` solo comprueba `public/vendor` y `v7`. Mejora: agregar `&& grep -q construir …/reporte.md`.
4. **Paso 4a:** «si Pint modifica un archivo fuera de las rutas del commit» no tiene un comando que lo compruebe. El paso 1 ya fija el estado previo del árbol, así que el riesgo es bajo.

**Lo que no pude comprobar:**
- **Lista de 4b:** no pude confirmar que esté completa, porque en esta sesión no hay `grep` ni `git grep`. El plan se apoya en el `git grep -l` que hizo el arquitecto el 2026-12-06.
- **SHA del pin v7** (`3d3c42e5…`): tampoco lo pude verificar, porque no tengo red. El plan ya lo cubre con la comprobación de la referencia del tag antes del push.
- **`e2e/package-lock.json`:** existe y no está excluido, porque la exclusión compara la ruta relativa completa. El candado general ya lo recorría, así que no cambia nada.

CRITICA: SIN_OBJECIONES
