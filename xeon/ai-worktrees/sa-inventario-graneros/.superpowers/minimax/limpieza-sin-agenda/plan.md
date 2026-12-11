# Plan: limpieza-ghcr.yml sin agenda (solo workflow_dispatch) — inventario-graneros

## Objetivo

Quitar el disparador `schedule:` (cron `17 5 * * 0`) de `.github/workflows/limpieza-ghcr.yml` y dejar solo
`workflow_dispatch` (con `simular` = true por omisión, que ya existe). Motivo: César no autorizó borrar imágenes de
GHCR y la corrida semanal borraba de verdad, porque en el evento `schedule` no hay input y
`SIMULAR: ${{ github.event_name == 'workflow_dispatch' && inputs.simular || 'false' }}` vale `false`. Entre el 11-oct y
el 29-nov las corridas semanales de la organización borraron ≈513 versiones. El workflow ya está deshabilitado en
GitHub (`disabled_manually`); este cambio hace que no vuelva a borrar solo aunque alguien lo rehabilite.

## Diagnóstico

Base: `443369d5df7fc807e6420fb68a31623b3163f56b` (develop de `Graneros-Municipalidad/inventario-graneros`).

- `.github/workflows/limpieza-ghcr.yml:4`: «… nunca se borra ninguna. Una vez por semana» (comentario de cabecera).
- `.github/workflows/limpieza-ghcr.yml:24-26`: `on:` / `  schedule:` / `    - cron: '17 5 * * 0'`.
- `.github/workflows/limpieza-ghcr.yml:64`: «# En la ejecución programada no hay input: ahí se borra de verdad.»
- `docs/OPERACION.md:20`: la tabla dice «Domingos 05:17 UTC y manual.» para la limpieza de GHCR.
- Ningún test del repo exige `schedule` ni `cron` en este workflow (revisado: `tests/Unit/LimpiezaGhcrTest.php` y
  afines solo extraen el guion del paso).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**: es borrar dos líneas de YAML y ajustar tres comentarios.

## Tarea 1: quitar la agenda de limpieza-ghcr.yml

### Cambio exacto (y nada más)

En `.github/workflows/limpieza-ghcr.yml`:

1. En la línea 4, reemplazar el final `Una vez por semana` por `Al lanzarlo a mano` (el resto de la línea igual).
2. Insertar estas tres líneas inmediatamente ANTES de la línea en blanco que precede a `on:` (o sea, justo después de
   la última línea de comentario de la cabecera), tal cual:
   ```
   #
   # Sin agenda (4-dic-2026): César no autorizó borrar imágenes de GHCR y la corrida semanal
   # borraba con simular=false. Solo se lanza a mano y, por omisión, simula.
   ```
3. Borrar las dos líneas `  schedule:` y `    - cron: '17 5 * * 0'` (queda `on:` seguido de `  workflow_dispatch:`).
4. Reemplazar la línea de comentario `# En la ejecución programada no hay input: ahí se borra de verdad.` por
   `# Solo se borra de verdad si quien lo lanza desmarca «simular».`, con la MISMA sangría.
5. En `docs/OPERACION.md`, reemplazar la celda `| Domingos 05:17 UTC y manual. |` por `| Solo manual (sin agenda desde el 4-dic-2026). |`.

No se toca la expresión `SIMULAR`, ni `KEEP`, ni `PAQUETES`, ni el guion, ni ningún otro archivo.

### Prueba de aceptación (la escribió el arquitecto; no se edita)

`.superpowers/minimax/limpieza-sin-agenda/comprobar.py` reconstruye el archivo esperado desde `443369d5df7fc807e6420fb68a31623b3163f56b`
aplicando exactamente los cambios de arriba y exige igualdad byte a byte, que `on:` tenga solo `workflow_dispatch`, que
`simular` sea `true` por omisión y que no cambie ningún otro archivo fuera de `.superpowers/`.

### Pasos, en este orden

1. Rojo (antes de tocar nada):
   `bash $S/verificar.sh limpieza-sin-agenda 1 --rojo 'python3 .superpowers/minimax/limpieza-sin-agenda/comprobar.py 443369d5df7fc807e6420fb68a31623b3163f56b'`
2. Hacer el cambio exacto.
3. Verde:
   `bash $S/verificar.sh limpieza-sin-agenda 1 'python3 .superpowers/minimax/limpieza-sin-agenda/comprobar.py 443369d5df7fc807e6420fb68a31623b3163f56b && timeout 90 actionlint -shellcheck= .github/workflows/limpieza-ghcr.yml'`
4. Commit local: `git -c core.fsmonitor=false commit -m "<mensaje>" --only -- .github/workflows/limpieza-ghcr.yml docs/OPERACION.md` (el `-m` va ANTES de `--`) con un mensaje en español,
   por ejemplo «ci(ghcr): limpieza solo a mano, sin agenda» y en el cuerpo el porqué (César no autorizó borrar
   imágenes; la corrida semanal borraba con simular=false). Sin ninguna línea Co-Authored-By ni atribución a IA.

(`$S` = `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.)

### Verificación final

- `bash $S/verificar.sh limpieza-sin-agenda final 'python3 .superpowers/minimax/limpieza-sin-agenda/comprobar.py 443369d5df7fc807e6420fb68a31623b3163f56b && timeout 90 actionlint -shellcheck= .github/workflows/limpieza-ghcr.yml'`
- `bash $S/verificar.sh limpieza-sin-agenda final 'red-team-fuzzer .'`
- `bash $S/verificar.sh limpieza-sin-agenda final 'universal-pattern-detector --with-semgrep .'`

En los escáneres, salida 1 = hallazgo alto: si está en un archivo de esta tarea se corrige; si está en otro archivo
(previo, ajeno) no se toca: se escribe `bloqueo.md` y se detiene. Nunca se reformula un comando.

### Reintentos

Si `actionlint` sale 124 (tiempo), se repite una sola vez; un segundo 124 → `bloqueo.md`. Si el rojo del paso 1 sale
0, el árbol no es la base: `bloqueo.md` y detenerse.

## Restricciones

Sin docker, sin composer/npm install, sin CARGA_MAX_*, no tocar `.githooks`, vendor, otros workflows ni tests; no
editar `verificacion.txt` ni este plan ni `comprobar.py`. Sin push. No habilitar ni lanzar el workflow en GitHub.

## Fuera de alcance

La expresión `SIMULAR`, el prefijo `/orgs`/`/users`, `KEEP`, la vuelta atrás del despliegue y cualquier otro workflow.

## Sellado sin nueva crítica

Se sella con `ARQ_CRITICA_PLAN=0`: el cambio es mecánico (dos líneas de YAML y tres comentarios), está fijado byte a
byte por `comprobar.py` y se probó en una copia desechable (verde y `actionlint` 0). En este momento gemini/agy está
vetado (rota el token de César), Copilot no critica repos municipales y Opus es último recurso.

## Datos de cliente: no

PLAN_LISTO
