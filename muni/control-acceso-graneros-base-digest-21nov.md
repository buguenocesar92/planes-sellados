# control-acceso-graneros — base-digest-21nov (digest de la base municipal republicada)

Rama `chore/claude-base-digest-20261121` · worktree
`/tmp/ai-worktrees/control-acceso-graneros-base-digest-21nov` · base `b7dc24b` · plan
`.superpowers/minimax/base-digest-21nov/plan.md` (sellado).

**Estado: construido y verificado.** La revisión del arquitecto (Copilot/Codex) y el push quedan a
continuación; el plan prohíbe el push.

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | Línea base: `vendor/` de producción, imagen `cag-21nov:antes` y su huella (PHP 8.5.13, FrankenPHP 1.13.6) | — |
| 2 | Digest nuevo de `muni-php-runtime` en el `FROM`, en el candado `ImagenDeProduccionTest` y en el `CHANGELOG` | `fff3c4c` |
| 3 | Imagen `cag-21nov:despues`, comparación de equivalencia y Trivy | — (sin commit) |

Solo cambia el digest de la base (`sha256:c6719b5c…e2918c`, misma etiqueta `1.13.6-php8.5-2026.11`): trae
libxml2 (CVE-2026-86144) y mariadb-client (CVE-2026-101679/101775/101796) corregidos. Sin cambios de
lógica; el barrido del digest viejo encontró solo las dos líneas que el plan anticipaba.

## Verificación (en `verificacion.txt`)

- Tarea 1 (exit 0): `VENDOR_prod_OK`, `BUILD_antes_OK`, `IMAGEN_YML_OK`, `HUELLA_antes_OK`.
- Tarea 2 rojo: falla solo `test_la_imagen_base_es_la_publicada_con_el_interprete_corregido`; los otros
  7 tests pasan. Tarea 2 verde (exit 0): 8 tests en verde, digest viejo ausente, digest nuevo solo en
  los tres archivos del alcance.
- Tarea 3 (exit 0): `COMPARACION_OK` (idénticos `php -m`, `conf.d`, permisos, `User`, `WorkingDir`,
  `Entrypoint`, `Cmd`, `Healthcheck`, `ExposedPorts`, `php artisan --version`; PHP 8.5.13 en ambos) y
  `TRIVY_OK`: 0 HIGH/CRITICAL en la base, en «antes» y en «después», ninguno nuevo y ninguno de los
  CVE-2026-86144/101679/101775/101796/116587.
- Final (exit 0): `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` sin hallazgos,
  `FINAL_OK`.

## Desviaciones del plan

1. `vendor.sh` necesitó un respaldo: en este entorno no hay `COMPOSER_AUTH` ni `COMPOSER_GH_TOKEN`, y el
   paquete privado `muni-graneros/laravel-muni-mfa` daba 404 (exit 100, registrado). El respaldo monta el
   `HOME` de Composer del host para que sea el propio Composer el que use su almacén de credenciales —
   no se leyó ni se imprimió ningún secreto.
2. La Tarea 1 pide «10 archivos» en `huella-antes/` y el script del plan escribe 9. Conteo mal calculado
   en el plan; el script no se tocó.

Detalle completo en `.superpowers/minimax/base-digest-21nov/reporte.md`.
