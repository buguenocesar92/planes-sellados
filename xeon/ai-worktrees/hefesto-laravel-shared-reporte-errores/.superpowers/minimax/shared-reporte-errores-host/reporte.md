# Reporte de construcción — `shared-reporte-errores-host`

Repo `hefesto-laravel-shared` (Hefesto, `buguenocesar92`), rama `bugfix/claude-reporte-errores-host`
desde `origin/develop` (9681df1). Worktree `~/ai-worktrees/hefesto-laravel-shared-reporte-errores`.
Plan sellado: `.superpowers/minimax/shared-reporte-errores-host/plan.md`.

## Qué se implementó

### Tarea 1 — `fix(errores)` (commit 8d54085)

- `src/Errores/ReporteDeErrores.php`
  - `AJENOS` pasa de `['sentry.io']` a `['sentry.io', 'glitchtip.com']`, con la nota en el docblock de la
    constante: GlitchTip en la nube (`app.glitchtip.com`) también es un servicio extranjero; lo que se acepta
    es el GlitchTip autoalojado, en un dominio propio.
  - Normalización del host: se recorta **exactamente un** punto final (`substr($host, 0, -1)`). Si después
    queda vacío o vuelve a terminar en punto (dos o más puntos finales, que no es un nombre DNS válido), el
    host se trata como ilegible: mismo `Log::warning` de DSN no interpretable y `return false`.
  - El aviso de host ajeno informa el host ya normalizado (`['host' => $host]`).
  - No cambia nada más: la firma, el resto de los mensajes y la comparación por sufijo
    (`$host === $ajeno || str_ends_with($host, '.'.$ajeno)`) quedan como estaban.
- `tests/Errores/ReporteDeErroresTest.php`: los cuatro tests del plan, literales (6 casos de rechazo con
  punto final / GlitchTip, 3 casos que se siguen aceptando, 3 hosts ilegibles con su aviso, y el aviso con
  el host normalizado).
- `README.md:100`: la fila de `Errores\` pasa a «rechaza DSN de Sentry y de GlitchTip en la nube (acepta el
  GlitchTip autoalojado); las trazas no salen del país».

### Tarea 2 — `docs(changelog)` (commit ed0fbc1)

- `CHANGELOG.md`, bajo `## [Sin publicar]`, la entrada `### Seguridad` que pide el plan, con su motivo
  (H-05 de la auditoría del 2026-12-01) y la advertencia de que los sistemas tienen que subir esta versión
  de shared antes o junto con la de candados.

Sin versión, sin tag, sin publicación: eso está en «Fuera de alcance» del plan.

## Verificación

Todo quedó registrado en `verificacion.txt` con su código de salida real (`verificar.sh`), en orden y sin
bloques intercalados:

| Tarea | Comando | Resultado |
|---|---|---|
| 1 (rojo) | `pest tests/Errores/ReporteDeErroresTest.php` sin el arreglo | 10 failed, 18 passed → exit 1 (rojo) |
| 1 (verde) | el mismo archivo con el arreglo | 28 passed → exit 0 |
| 2 (verde) | suite completa | 629 passed, 14 skipped, 1 risky, 0 failed → exit 0 |
| final | `./vendor/bin/pint --test` | passed → exit 0 |
| final | `phpstan analyse` (nivel 8, sin baseline) | No errors → exit 0 |
| final | suite completa con `carga-segura` (comando del plan) | 629 passed, 0 failed → exit 0 |
| final | `composer audit --no-dev --format=plain` | sin avisos → exit 0 |
| final | `red-team-fuzzer .` | 0 ALTO, 0 MEDIO → exit 0 |
| final | `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 0 BAJO → exit 0 |

Los 14 skipped son los de MariaDB y PostgreSQL, que necesitan Docker (prohibido en esta corrida); el 1
risky es del conjunto de la suite y no está en el archivo de `Errores\`, que pasa entero.

### Nota sobre `verificacion.txt`

La primera pasada del archivo se regeneró completa: un comando (`composer audit`) se lanzó mientras el
bloque de la suite seguía abierto y quedó anidado, y el analizador de la compuerta marca el bloque exterior
como «interrumpido». Se borró el archivo y se volvió a correr todo, en orden y de a uno, con
`verificar.sh`: cada bloque del archivo final lo abrió y lo cerró la misma llamada, y el bloque en rojo se
volvió a obtener con el código sin el arreglo (`git show 2072ecc:src/Errores/ReporteDeErrores.php`),
restaurando después el archivo desde el índice. Ningún bloque del `verificacion.txt` final está escrito a
mano.

## Comprobaciones previas a la revisión

- `git diff 9681df1 -- composer.json phpunit.xml phpstan.neon .github`: vacío.
- `grep -E "docker|inspect|_PASSWORD|CARGA_MAX"` sobre el diff: sin coincidencias.
- Árbol de trabajo limpio: los dos commits son `8d54085` y `ed0fbc1`.

## Fuera de alcance (no se hizo, a propósito)

- Sin push, sin PR, sin merge: el plan deja la versión, el tag y la publicación del paquete fuera de
  alcance, y el anexo del arquitecto para este lote reserva el push/PR y los pasos `final` pesados para el
  arquitecto y el CI.
- Lista blanca de hosts propios, política de destinos permitidos (SSRF por DSN) y otros SaaS de reporte de
  errores: fuera de alcance en el plan.
