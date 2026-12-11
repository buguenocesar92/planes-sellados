Ya terminé de revisar el plan contra el código. Hice la parte de git y shell leyendo archivos: en esta sesión no hay shell, así que no pude correr `git`, `jq` ni los escáneres.

**Lo que coincide con el plan:**
- El test `tests/Feature/MuniUiAlDiaTest.php:9-17` hoy exige `^0.22` y `v0.22.2`.
- Las marcas de `:32-34` son las que el paso 5 busca con `grep`.
- `CHANGELOG.md:7` es `## Sin publicar` y `:9` es `### 2026-12-05 · Dependencias`.
- La tabla de `CLAUDE.md:250-256` tiene solo tres filas (framework v13.44.1, livewire v4.4.10, filament v5.12.3).
- `composer.json:16` deja `filament-shield` en `~4.2.0` y `:23` sube `laravel-muni-ui` a `^0.24`. El lock trae `filament/*` en `v5.12.4` (`composer.lock:1572`).
- `verificar.sh` corre el comando con `bash -c`, así que `<(...)` funciona y `--rojo` existe.
- `carga-segura` acepta cualquier nombre de perfil, y los scripts de `/home/cesar/ai-worktrees/dev26/` existen.
- La CI (`.github/workflows/ci.yml:102`) corre `pint --test` sobre todo el repo y Pest.

## Objeciones

1. **`filament:assets` puede escribir fuera de las cuatro carpetas que se agregan (paso 2 → paso 6 y verificación final 2).** Filament publica los assets de cada plugin registrado en `public/js/<paquete>/` y `public/css/<paquete>/`. No queda limitado a `public/{js,css,fonts}/filament`. Si muni-ui u otro plugin registra un asset, quedan archivos sin agregar ni commitear. Entonces `git status --porcelain` falla al final, sin instrucción de qué hacer.
   **Corrección:** tras `filament:assets`, agregar `git -c core.fsmonitor= status --porcelain -- public | grep -vE '^.. public/(vendor/muni-ui|js/filament|css/filament|fonts/filament)/'`. Si imprime algo, `bloqueo.md` con la salida y terminar.

2. **La v0.24 podría publicar más de tres archivos en `public/vendor/muni-ui` (verificación final 3).** El paso 2 hace `git add -- public/vendor/muni-ui` completo, pero la verificación final 3 rechaza cualquier archivo distinto de los tres conocidos. Un archivo nuevo legítimo del tag `muni-ui-filament` deja al implementador en un fallo sin salida. Tampoco quedaría cubierto por el dataset del test (`:23-27`).
   **Corrección:** después de `vendor:publish`, listar `git status --porcelain -- public/vendor/muni-ui`. Si aparece un archivo fuera de los tres, `bloqueo.md` y terminar. No se agrega al commit ni se toca el dataset.

3. **El bloque de `CHANGELOG.md` trae versiones escritas a mano que nada verifica (paso 4).** El texto dice `v0.24.0`, `v5.12.4`, `v13.45.0` y `4.2.0`. `tabla-versiones-ok.sh` solo compara la tabla de `CLAUDE.md` con el lock, no el CHANGELOG. Si una versión está mal (Laravel v13.45.0 no lo comprobé), queda publicada mal y todos los checks pasan.
   **Corrección:** agregar al paso 5 esta verificación:
   ```
   for p in "muni-graneros/laravel-muni-ui v0.24.0" "filament/filament v5.12.4" "laravel/framework v13.45.0" "bezhansalleh/filament-shield 4.2.0"; do set -- $p; test "$(jq -r --arg n "$1" '.packages[]|select(.name==$n).version' composer.lock)" = "$2" || exit 1; grep -qF -e "$2" CHANGELOG.md || exit 1; done
   ```
   Si falla, `bloqueo.md`. El constructor no inventa la corrección.

4. **No está comprobado que los escáneres acepten `--base 3637162` (verificación final 4 y 5).** El CLAUDE.md global los documenta sin `--base` (`red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`). Una opción desconocida puede dar salida ≠0, que se lee como «hallazgo alto». También puede ignorarse en silencio y escanear todo el repo.
   **Corrección:** el arquitecto comprueba `--help` de ambos antes de sellar. Si no existe la opción, usar la forma documentada sin `--base`.

5. **No está dicho cómo se lanzan los comandos del paso 5 y de la verificación final.** Aparecen como `bash $S/verificar.sh …` directos, pero «Cómo se corre cada verificación» exige `setsid nohup … &` y esperar el `fin`. Un ejecutor literal hará una cosa u otra.
   **Corrección:** decir en el paso 5 y en «Verificación final»: «cada línea se lanza con la plantilla de “Cómo se corre cada verificación”, sustituyendo `<N|final>`, `[--rojo]` y `<comando literal>`».

6. **El paso 2 puede fallar si una de las cuatro rutas no existe.** No pude confirmar que existan `public/css/filament` ni `public/fonts/filament`; `public/js/filament` sí existe. Si alguna no existe tras `filament:assets`, `git add -- …` y luego `git commit --only -- …` abortan con «pathspec did not match».
   **Corrección:** antes del `git add`, `test -d` para cada una. Si falta alguna, `bloqueo.md` con `ls public/{js,css,fonts}` y terminar.

7. **El rojo del paso 1 también pasa si `vendor/` no está instalado.** `cmp -s` contra un archivo inexistente sale 1, así que el rojo «pasa» aunque `composer install` del Paso 0 no haya corrido.
   **Corrección:** anteponer a ese comando `test -f vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui-filament.css || exit 2;`. Además, en el paso 5, `test "$(jq -r '.version' vendor/muni-graneros/laravel-muni-ui/composer.json 2>/dev/null || true)" != ""`, o comparar con `vendor/composer/installed.json`, para confirmar que lo instalado es la v0.24.0.

8. **Ningún paso del plan ejecuta el test cambiado ni prueba que el tema republicado funcione; quedan para la CI.** La CI corre Pest, Pint y PHPStan, pero nada local los cubre. Por eso la aprobación queda provisional hasta la CI (`ci-github.sh`), y eso hay que declararlo.
   **Corrección:** en «Fuera de alcance», hacer de `ci-github.sh` en verde una condición de cierre, no un agregado opcional. Que `revisar` no apruebe definitivamente sin esa línea en `verificacion.txt`.

CRITICA: OBJECIONES
