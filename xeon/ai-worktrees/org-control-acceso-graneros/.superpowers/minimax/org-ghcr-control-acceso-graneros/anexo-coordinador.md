# Anexo del arquitecto (2-dic)
Los tests existentes del repo mandan sobre la posición de los pasos. En control-acceso, `tests/Feature/Seguridad/DespliegueEsperaAlCiTest.php:87` exige que el paso `if: github.event_name == 'workflow_dispatch'` (la verificación de que el CI está verde para ese commit) sea el PRIMER paso (índice 0) del job que construye la imagen. El paso que escribe `IMAGEN=` en `$GITHUB_ENV` va inmediatamente DESPUÉS de esos chequeos de CI, nunca antes, y siempre antes del primer uso de `IMAGEN`.
Antes de tocar un workflow, busca en `tests/` los tests que lo parsean (`grep -rln "workflows/<archivo>" tests/`) y respeta lo que exigen (orden de pasos, nombres de jobs, permisos, concurrencia). Si un test existente choca con el plan, gana el test existente: ajústate a él y anótalo en el mensaje del commit.

## Corrección pendiente en control-acceso (CI del PR #191, job «Pint + Pest»)
`Tests\Feature\Seguridad\DespliegueEsperaAlCiTest > el redespliegue manual también exige un CI verde para ese commit` falla en la línea 87
(`$pasos->search($verificacion)` da 1, se espera 0): el paso de `IMAGEN` quedó primero en `jobs.construir.steps` de `.github/workflows/imagen.yml`.
Muévelo justo después del paso de verificación del CI (y de cualquier otro chequeo de CI que vaya al inicio). Ajusta el caso 4 de
`tests/Unit/ImagenOrganizacionTest.php` si hiciera falta (sigue exigiendo que la definición vaya antes del primer uso).
Regístralo como tarea 1: `--rojo` con `bash -c 'python3 -c "import yaml,sys;s=yaml.safe_load(open(\".github/workflows/imagen.yml\"))[\"jobs\"][\"construir\"][\"steps\"];sys.exit(0 if s[0].get(\"if\")==\"github.event_name == '"'"'workflow_dispatch'"'"'\" else 1)"'` antes del cambio y en verde después.
Luego vuelve a registrar las entradas `final` locales del plan. No ejecutes Pest en local.

## actionlint
En este equipo `actionlint` con shellcheck se cuelga en algunos workflows (también en origin/develop). Registra la entrada final como `timeout 60 actionlint -shellcheck= .github/workflows/*.yml`, nunca `actionlint` a secas ni con shellcheck.

Corrección: en vez de actionlint usa `bash ~/.local/share/arquitecto-carriles/lint-workflows.sh` (actionlint completo salvo su integración de shellcheck, que se cuelga por el límite de pipes del usuario, más shellcheck sobre cada run:). Regístralo como entrada final.
