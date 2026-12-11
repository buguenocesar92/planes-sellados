Terminé de contrastar el plan con `tools/ci/*.sh`, `.github/workflows/ci.yml`, `JobsLivianosEnGitHubTest.php` y la crítica anterior.

# Crítica de `seg-ci-filtros-r2`

El plan ya incorpora las cuatro objeciones de `critica-plan-r1.md`:
- la base `develop` en la regla 1, con el caso b2;
- los saltos con `probado=true` limitados a `PARES_DE_SALTO`;
- `sort` en lugar de `array_pop`;
- las dos pasadas en `ci-listo.sh`.

Lo que dice de `ci.yml` coincide con el árbol de trabajo:
- los `if` literales en `:283`, `:586`, `:926` y `:963`;
- el job `ci-listo` en `:1762-1774`, con `always()` y `NECESIDADES` a nivel de job;
- la regex de `cambios-terreno` en `:1169`, que no calza con ningún prefijo exento;
- el `if` del emulador en `:1185`.

`vision/app/caras.py` existe, así que la prueba final en un PR real es viable.

Quedan cuatro problemas. Los cuatro están en el candado de deriva y en los comentarios: el constructor puede leerlos de dos maneras, y en dos casos el test pasaría aunque el código esté mal.

1. **La regla R3 para `ls-files` es ambigua y, leída al pie de la letra, marca cualquier `ls-files` dentro de un arreglo PHP, aunque lleve pathspec.** El plan dice «`ls-files` sin pathspec (seguido de `'`, `"`, `]` o fin de línea)». En `new Process(['git', 'ls-files', 'resources/'])`, a `ls-files` le sigue `'`, que es su propia comilla de cierre, así que se detecta igual que el control `['git', 'ls-files']`. La medición «R3: 0 coincidencias» no dice con qué expresión se hizo. Si existe un `ls-files` con pathspec en `tests/**`, el constructor termina en `bloqueo.md` por un falso positivo.
   - **Corrección:** fijar la expresión literal `/ls-files['"]?\s*(\]|\)|$)/`, es decir, `ls-files` más, a lo sumo, su comilla de cierre, seguido de `]`, `)` o fin de línea.
   - Agregar el control NO detectado `new Process(['git', 'ls-files', 'resources/'])`.
   - Agregar el control detectado `git ls-files` en una línea `.sh`.

2. **R3 no detecta la forma más común del recorrido amplio.** El plan exige que el argumento vaya «seguido inmediatamente de `)`». Por eso no detecta `new RecursiveDirectoryIterator(base_path(), FilesystemIterator::SKIP_DOTS)`, la forma habitual, que pasa banderas. Tampoco detecta `Finder::create()->in(base_path())->name(...)` si hay espacios dentro del paréntesis. El candado no vería justo lo que dice vigilar.
   - **Corrección:** «seguido de `)` o `,`, con espacios opcionales antes».
   - Agregar el control detectado `new RecursiveDirectoryIterator(base_path(), FilesystemIterator::SKIP_DOTS)`.
   - Agregar el control detectado `File::allFiles( base_path() )`.

3. **No está definido cómo clasifica el helper `filtrosPorRutaCiDeriva(array $archivos)` los archivos de control temporales.**
   - R3 aplica «solo en `tests/**` y archivos de Vitest».
   - La tabla de extensiones depende del directorio, y uno de los controles es «un `.sh` bajo un directorio de fixtures».
   - Los controles se crean en `sys_get_temp_dir()`, fuera de `tests/`. Con la firma actual, un helper que clasifica por ruta real no aplicaría R3 ni la tabla, y los controles R3 darían «no detectado».

   Sin una firma fijada, el constructor puede ajustar la clasificación hasta que los controles pasen.
   - **Corrección:** fijar la firma `filtrosPorRutaCiDeriva(array $archivos): array`, con `$archivos` de la forma `array<string ruta_relativa_al_repo, string contenido>`. La clasificación por directorio y extensión usa SOLO la clave.
   - Los controles se pasan con claves sintéticas como `tests/fixtures/x/control.sh`, `tests/Unit/ControlTest.php` y `resources/js/x.test.ts`.
   - Un segundo helper, `filtrosPorRutaCiArchivosDelRepo(): array`, hace el recorrido real con las exclusiones y entrega esa misma forma.
   - Agregar un control que cobre la tabla: `$x = new RecursiveDirectoryIterator(base_path());` con la clave `app/Foo.php` NO se detecta, porque R3 no aplica fuera de `tests/**`.

4. **Dos de los comentarios que el plan pide corregir no tienen una aserción que los verifique.**
   - El de `ci.yml:4-6` solo se cobra como «no contiene `El push directo a develop NO gasta CI`»: borrar las tres líneas pasa el test sin decir que el push a develop corre el CI completo.
   - El de la constancia `ci-arbol-*` (árbol `:233-235`) dice «lo cobra `FiltrosPorRutaDelCiTest`», pero no da el texto, así que no se puede verificar.
   - Los comentarios de cabecera de `cambios` y `ci-listo` tampoco tienen aserción. Hoy `:253-256` y `:1757-1761` no dicen que ante un fallo de `cambios` se relanza la corrida, como exige «Fuera de alcance».

   **Corrección:** fijar subcadenas literales y exigirlas con `toContain` sobre el texto crudo de `ci.yml`:
   - `El push a develop corre el CI completo`
   - `Un PR filtrado también deja la constancia`
   - `«CI listo» es el check que resume ci.yml`
   - `Si falla «¿Qué cambió en este PR?», se relanza la corrida`

   Agregar cada una como línea del checklist de `commits.md`.

CRITICA: OBJECIONES
