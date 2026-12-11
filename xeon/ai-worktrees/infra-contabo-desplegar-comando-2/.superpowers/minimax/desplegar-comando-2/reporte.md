# Reporte del constructor: desplegar-comando-2

Tareas 1 a 6 hechas, un commit local por tarea (sin push, merge ni PR):

| Tarea | Commit | Qué |
| --- | --- | --- |
| 1 | 766a8c4 | `scripts/desplegar-cf.sh` (cliente de Cloudflare, túnel de la isla, diario), stubs `hefesto-cf-curl` y `hefesto-make`, ayudante y `hefesto-desplegar-cf.bats` (10 pruebas) |
| 2 | 9b16b56 | `roles/islas/files/isla-operar`, `make isla-operar`, tarea de Ansible y `isla-operar.bats` (9 pruebas + 7 de `islas-desplegar-rol.bats`) |
| 3 | 6d7985d | `--aplicar --etiqueta`, `--revertir aplicar\|retirar` no soportado, salida 5 (11 pruebas) |
| 4 | d2174ca | `--cortar` y `--revertir cortar` (15 pruebas) |
| 5 | fed46b7 | `--retirar` con verificación de CNAME colgante (16 pruebas) |
| 6 | b183be7 | README |

## Pendiente (no es del constructor)

- **Falta el final remoto.** Por el bloqueo de CI del anexo (facturación de Actions) no corrí ni registré `gh pr checks`,
  `gh run` ni nada remoto. Lo corre el arquitecto cuando vuelva el CI. Siguen para el CI del PR: bats completo, yamllint,
  ansible-lint, `make shellcheck` de todo el repo, gitleaks (los valores `cfprueba_NOESREAL_…` y `SECRETOTUNELPRUEBA…`
  llevan `gitleaks:allow`), PHPStan y Pest.
- Sin Docker ni suite completa en local, según la regla del 2-dic.
- Escáneres registrados con `final` y también con la tarea 6 (H10): `red-team-fuzzer .` 0 ALTO / 0 MEDIO;
  `universal-pattern-detector --with-semgrep .` 0 ALTO / 0 MEDIO (solo avisos de complejidad ciclomática informativos).
- Un test falla en la base y sigue fallando igual (verificado en un worktree de `0286236`):
  `hefesto-desplegar.bats` «proyecto: la isla generada pasa la validación del rol islas junto a portal, control y calify».
  Es del entorno (el rol falla por un token de sops que el fixture no trae); no lo toqué.
- `.superpowers/minimax/desplegar-comando-2/plan.md` aparece modificado en `git status` desde antes de empezar; no es mío.

## Desviaciones del plan, todas por el anexo del coordinador y la crítica

El anexo manda aplicar los hallazgos H1 a H10 de `critica-opus.md`, y eso obligó a tocar tests que el plan daba por fijos:

- **H3** (primer despliegue): `--aplicar` con el diario sin etiqueta corre `apply TAGS=firewall`, `make confirmar`,
  `apply TAGS=respaldos` y luego `apply TAGS=islas`. El stub `hefesto-make` suma `confirmar`
  (`STUB_MAKE_CONFIRMAR_RC`, `STUB_MAKE_CONFIRMAR_SALIDA`); solo vale `CONFIRMADO` o `NADA PENDIENTE`. Cambié los dos
  tests de `hefesto-desplegar-aplicar.bats` que comparaban la secuencia de `make` del primer despliegue, y agregué dos
  pruebas nuevas. Duda abierta: usé `TAGS=firewall` tal como lo fija la decisión; el Makefile usa `vpn_acceso,firewall`
  en `ACCESO_FIREWALL`, por si el arquitecto prefiere ese par.
- **H4**: `isla-operar` reenvía la salida de `isla-desplegar` (stdout y stderr juntos) recortada a 4000 bytes y con `| `
  delante de cada línea; cambié la aserción de la primera línea en `isla-operar.bats` y agregué la prueba de falsificación.
- **H1**: `make isla-operar` solo toma `ETIQUETA` si viene de la línea de comandos (`$(origin ETIQUETA)`), más su prueba.
- **H5**: `cf_cargar` lee el token con `IFS= read -r … < <(sops …)`.
- **H6**: corregí el espacio faltante del `grep` de `hefesto-desplegar-cf.bats` (autorizado).
- **H2, H7, H8, H9**: implementados con sus pruebas (retiro solo borra lo que apunta al túnel o el A VPN a
  `wg_servidor_ip`; write-ahead del corte comprobado; `ENTRADA_NO_TUNEL` en cortar y retirar; túnel purgado 1003 al retomar).
- **Apex y www** (decisión de César): `APEX_PROTEGIDO` (3) en `cf_nombre_ok` y en `cf_api` para POST/PUT; cortar y retirar
  revisan todos los nombres de la isla antes de llamar a Cloudflare. `islas_apex_corte_aprobado: true` lo levanta.
- El stub `hefesto-cf-curl` del plan no soportaba `GET` por id y el test 2 de `-cf.bats` lo exige: agregué ese caso.
- `tests/hefesto-desplegar.bats`: reemplazado el test de `NO_DISPONIBLE` como indica el paso 6 de la tarea 3.

## Notas

- `hefesto-desplegar.sh` lleva un `# shellcheck disable=SC2016` global: todos los filtros de jq usan `$variables` de jq
  entre comillas simples.
- Si la publicación del PR de retiro falla, la sesión queda en `retirar/<slug>`; la corrida siguiente pide volver a
  `main` (`RAMA_NO_MAIN`). Igual que ya ocurre con las ramas `desplegar/<slug>`.
- En `--retirar`, el fallo de `cortar-entrada` se trata como `RETIRO_FALLIDO` (el plan no lo fija); `snapshot` con
  `horas` distinto de cero o no numérico es `RETIRO_SIN_RESPALDO`.
