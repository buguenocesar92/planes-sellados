# Anexo del arquitecto (2-dic)
Los tests existentes del repo mandan sobre la posición de los pasos. En control-acceso, `tests/Feature/Seguridad/DespliegueEsperaAlCiTest.php:87` exige que el paso `if: github.event_name == 'workflow_dispatch'` (la verificación de que el CI está verde para ese commit) sea el PRIMER paso (índice 0) del job que construye la imagen. El paso que escribe `IMAGEN=` en `$GITHUB_ENV` va inmediatamente DESPUÉS de esos chequeos de CI, nunca antes, y siempre antes del primer uso de `IMAGEN`.
Antes de tocar un workflow, busca en `tests/` los tests que lo parsean (`grep -rln "workflows/<archivo>" tests/`) y respeta lo que exigen (orden de pasos, nombres de jobs, permisos, concurrencia). Si un test existente choca con el plan, gana el test existente: ajústate a él y anótalo en el mensaje del commit.

## actionlint
En este equipo `actionlint` con shellcheck se cuelga en algunos workflows (también en origin/develop). Registra la entrada final como `timeout 60 actionlint -shellcheck= .github/workflows/*.yml`, nunca `actionlint` a secas ni con shellcheck.

Corrección: en vez de actionlint usa `bash ~/.local/share/arquitecto-carriles/lint-workflows.sh` (actionlint completo salvo su integración de shellcheck, que se cuelga por el límite de pipes del usuario, más shellcheck sobre cada run:). Regístralo como entrada final.
