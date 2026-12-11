# ci-org-dueno: el CI del Xeon atiende repos de la organización Graneros-Municipalidad

## Diagnóstico
El 2-dic-2026 los 40 repos municipales pasaron de la cuenta de usuario `muni-graneros` a la organización
`Graneros-Municipalidad` (Enterprise). El token de gh sigue siendo el de la CUENTA `muni-graneros`, que es admin de
la organización. Hoy un solo valor, `CI_DUENO`, hace dos papeles distintos:
- dueño de los repos en las rutas de la API, en `despachador.sh:383,554,561,573,622,899,914,969-983,1027,1041,1197`;
- cuenta del token en `despachador.sh:1242` (`gh auth token --user "$CI_DUENO"`), igual que en `notificador-telegram.sh:87`,
  `cuota-github.sh:299`, `estado.sh:18`, `recoger-locks.sh:54`, `medir-cache.sh:24`, `tren.sh:397`,
  `volver-a-github.sh:15` e `instalar-despachador.sh:19`.
Con `CI_DUENO=muni-graneros`, `despachador.sh:561` descarta todos los runs, porque `head_repository.full_name` ahora es
`Graneros-Municipalidad/<repo>` y se lo trata como fork. Con `CI_DUENO=Graneros-Municipalidad`, en cambio, falla
`gh auth token --user Graneros-Municipalidad`, porque gh no tiene una cuenta con ese nombre.
Aparte, hay scripts que arman rutas con `muni-graneros/` literal. Un POST a un repo transferido no sigue la redirección
(`generate-jitconfig`, merge).

## Patrones de diseño (Refactoring Guru)
No amerita patrón: es separar dos valores de configuración y reemplazar literales. Un Strategy o un Adapter por dueño agregaría indirección sin ganancia. La única extracción es la función pura de comparación de cabeza (tarea 1, test 6), si hace falta para probarla.

## Tarea 1: separar la cuenta del token (CI_CUENTA) del dueño de los repos (CI_DUENO)
- `config.sh`: `CI_DUENO="${CI_DUENO:-Graneros-Municipalidad}"`. Debajo va la nueva `CI_CUENTA`. Si viene en el
  entorno, se respeta. Si no, vale `muni-graneros` cuando `CI_DUENO` es `Graneros-Municipalidad` (sin distinguir
  mayúsculas), y `CI_DUENO` en cualquier otro caso: así la instancia personal (`CI_DUENO=buguenocesar92`) queda igual.
  Agregar un comentario con el porqué.
- Todo `gh auth token --user "$CI_DUENO"` pasa a `"$CI_CUENTA"`, en los scripts de arriba y en `bot-telegram.py` y
  `alertas-enviar.sh` si piden token por CI_DUENO. Las rutas `repos/${CI_DUENO}/...` quedan como están.
- El log de arranque del despachador (`despachador.sh:1239`) muestra también `cuenta=${CI_CUENTA}`.
- `instalar-personal.sh`: `CUOTA_DUENOS_PROHIBIDOS` incluye `Graneros-Municipalidad` además de `muni-graneros`.

Tests de aceptación: archivo nuevo `tests/test-cuenta-dueno-organizacion.bats`. Reutiliza el arnés de
`tests/test-dueno-despachador.bats`, con un gh falso que registra sus argumentos.
1. Con `CI_DUENO=Graneros-Municipalidad` y sin CI_CUENTA, al cargar `config.sh` queda `CI_CUENTA=muni-graneros`.
2. Con `CI_DUENO=buguenocesar92` y sin CI_CUENTA, queda `CI_CUENTA=buguenocesar92`.
3. Con `CI_CUENTA=otra` explícita, se respeta.
4. Sin CI_DUENO en el entorno, `config.sh` deja `CI_DUENO=Graneros-Municipalidad`.
5. Una vuelta del despachador (el mismo modo que usa test-dueno-despachador.bats) con `CI_DUENO=Graneros-Municipalidad`
   y `CI_REPOS=seguridad-graneros` llama a `gh auth token --user muni-graneros` y arma rutas
   `repos/Graneros-Municipalidad/seguridad-graneros/...`. No aparece ninguna ruta `repos/muni-graneros/`.
6. Un run cuyo `head_repository.full_name` es `Graneros-Municipalidad/seguridad-graneros` NO se descarta como fork: el
   log no dice que lo ignora por cabeza ajena. Si el modo de prueba no permite verificarlo, mover la comparación de
   `despachador.sh:561` a una función pura testeable y probarla.
7. grep: `grep -rn 'auth token --user "\$CI_DUENO"' --include=*.sh --include=*.py .` (sin tests/) no devuelve nada.

Comando de verificación: `bats tests/test-cuenta-dueno-organizacion.bats tests/test-dueno-despachador.bats tests/test-config.bats tests/test-entidad-despachador.bats tests/test-instalar-personal.bats`

## Tarea 2: sacar las rutas literales a muni-graneros
En `release-main.sh`, `merge-verdes.sh`, `merge-gated.sh`, `cved-merge-release.sh`, `paso-cve.sh`,
`fusionar-desde-develop.sh`, `gate-8a51.sh`, `tren.sh` y `bot-telegram.py`: toda ruta de API o de repo
`muni-graneros/<repo>` (o `repos/muni-graneros/`, `-R muni-graneros/`) pasa al dueño `Graneros-Municipalidad`.
Donde el script ya cargue config.sh, se toma de `${CI_DUENO}`. `gh auth token --user muni-graneros` NO se toca: es la
cuenta.

Test de aceptación: `tests/test-sin-dueno-literal.bats`. Hace grep en los scripts de la raíz y en `host/` (sin tests/
ni docs/) y falla si encuentra `muni-graneros/`, `repos/muni-graneros` o `-R muni-graneros` en algo que no sea
comentario. `--user muni-graneros` y `CUOTA_DUENOS_PROHIBIDOS` están permitidos.
Comando de verificación: `bats tests/test-sin-dueno-literal.bats`

## Verificación final
`bats tests/*.bats` completo: todo lo que ya estaba en verde sigue en verde. `shellcheck -S warning` sobre los
archivos tocados, sin advertencias nuevas.

## Fuera de alcance
- No tocar systemd, /etc, /usr/local, sudo ni la instancia viva. El arquitecto integra y reinicia.
- No tocar el repo ci-xeon-personal ni ~/.config.
- Sin docker, sin credenciales ajenas y sin editar verificacion.txt a mano. Sin subir CARGA_MAX_TRABAJOS.
- Sin push.

PLAN_LISTO
