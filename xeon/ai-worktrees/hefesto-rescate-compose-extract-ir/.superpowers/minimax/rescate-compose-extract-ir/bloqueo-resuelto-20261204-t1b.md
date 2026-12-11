PARA: rutas no permitidas en codex-t1b (restauradas; las nuevas, en /home/cesar/ai-worktrees/_logs/cuarentena-rescate-compose-extract-ir-codex-t1b-20261204032903): tests/Generador/ComposeExtractIrValidadorTest.php
tests/Generador/fixtures/compose-extract-ir/extract-ir-alias-tercero.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-internal-false.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-montaje-rw.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-network-mode.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-ok.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-red-external.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-red-interna-sin-bloque.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-tercer-servicio.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-token-archivo-suelto.yml
tests/Generador/fixtures/compose-extract-ir/extract-ir-url-otro-host.yml

RESUELTO (arquitecto, 4-dic): era un error del script de la opción B, no de Codex. En t1b, la lista de rutas permitidas no incluía los archivos de t1a, que seguían sin commitear, y el script los tomó por intrusos y los movió a cuarentena. Se devolvieron sin cambios. Ahora el script valida solo lo que cambió cada paso de Codex (huella antes y después) y se reanuda con DESDE=t1b.
