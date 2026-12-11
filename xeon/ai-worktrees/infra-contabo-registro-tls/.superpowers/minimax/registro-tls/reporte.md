# Reporte registro-tls (constructor)

Commits locales (sin push): `0be329f` (tarea 1), `bf2c7dc` (tarea 2), el de la tarea 3 (`registro-tls: revisar…`) y
`260440c` (tarea 4). Ver `git log --oneline -4`.

## Qué falta (no lo hace el constructor)
- **Final remoto**: el tercer comando de `## Verificación final` (`gh pr checks`) NO se corrió: GitHub Actions de la
  cuenta personal no arranca jobs (bloqueo de CI, 2-dic 05:17) y el push/PR lo hace el arquitecto. Quedan para el CI del
  PR: bats completo, `make shellcheck` de todo el repo, yamllint/ansible-lint completos, gitleaks, `make islas-validar`.
- Revisión (`revisar`/`confirmar`): del arquitecto.

## Verificado en local (solo tests puntuales, por carga-segura)
- T1: `registro-tls-ca`, `sops-estructura`, `multi-servidor`, `nuevo-servidor` + shellcheck de los scripts: verde.
- T2: `registro-tls-ca`, `registro-tls-emitir` + shellcheck: verde.
- T3: los tres `registro-tls-*` + shellcheck: verde.
- T4: `registro-tls-islas`, `isla-portal-tunel`, `islas-tunel-previo`, `islas-secretos-archivo`, `hefesto-esquemas` (verde,
  70 pruebas); `hefesto-islas` + `isla-calify` (verde). yamllint de `islas/`, `roles/islas`, `docs/islas-portal-*.yml`.
- Final: `red-team-fuzzer .` (0 hallazgos) y `universal-pattern-detector --with-semgrep .` (1 BAJO en
  `scripts/hefesto-esquema.py:119`, archivo que este carril no toca).
- Diagnóstico fuera de la compuerta (verdes): `borde`, `islas`, `islas-canales-rol`, `islas-entrada`,
  `islas-runner-opcional`, `multi-servidor`, `rotacion-doc`, `restauracion-isla-rol`, `hefesto-graduacion`,
  `respaldos-rol`, `islas-tablero-rol`.

## Rojos que NO son de este carril (misma salida en un worktree limpio de HEAD)
- `tests/hefesto-desplegar.bats` prueba 14 «proyecto: la isla generada pasa la validación del rol islas…»: falla en
  HEAD por `ISLAS_SMOKE` (`smoke` llega como lista y validar.yml pide un mapa). Por eso en `verificacion.txt` hay dos
  entradas de la tarea 4 con `exit=1` (`… hefesto-islas.bats tests/hefesto-desplegar.bats` y `… hefesto-desplegar.bats`);
  el anexo pedía sumar `hefesto-desplegar` a la verificación de la tarea 4. El resto de esa suite (24 pruebas) pasa.
- `tests/islas-aislamiento-docker.bats`: `setup_file` falla (necesita Docker del host; no se corre aquí).

## Desvíos y decisiones (para el revisor)
- **Anexo vs. plan**: se aplicó el anexo (v3 del orden de despliegue, pg_hba final, subredes `10.210.2.112/28` y
  `10.210.2.96/28`, `REGISTRO_MIGRAR=0`, la CA `0444`). El contrato con hefesto-registro/portal quedó **en el README**
  (`### Registro: TLS verify-full`), porque `plan.md` no se edita. En infra-contabo no existe ningún target de
  `down`/`up` ni `bin/migrar` de control: `REGISTRO_MIGRAR=0` y el `down` sin `-v` quedan documentados como contrato
  de hefesto-registro, sin test de stub de docker (no hay código aquí que probar).
- **`publico: true`** se declara por consumidor (`secretos_archivos.app.publico: true`), no por archivo, y por eso
  `islas/portal.yml` no es idéntico al literal del plan (`{"uid":82,"gid":82,"publico":true,"archivos":{…}}`); el test
  del plan se ajustó. Lo rechaza validar.yml si el archivo o su VARIABLE contiene clave/key/password/token.
  El esquema `isla-v1` suma `publico` y `docker_pool`.
- **`docker_pool`** (campo nuevo de la isla, H6): control usa `["0/26","64/27"]` y `daemon-isla.json.j2` lo expande;
  sin el campo, `["0/25"]` como siempre.
- **H1**: solo se exime del chequeo de saltos de línea a las VARIABLES nombradas en `secretos_archivos` de esa isla; un
  multilínea no archivado sigue fallando (test).
- **H3**: las negaciones sueltas de los tests del plan pasaron a `run !` y las funciones del ayudante devuelven
  explícitamente.
- **H4/H7**: `revisar` usa `openssl verify -no_check_time` y, sin `--archivo`, compara la clave de sops con el
  certificado (nuevo ERROR «la clave del registro no corresponde al certificado»; no está en el plan).
- **H9**: validar.yml usa `fail` (no `assert`) y habla de «identificador de la CA» (AKI = SKI no verifica firma).
- **H10**: `scripts/nuevo-servidor.sh` suma `|pki/$nombre/[^/]+\.sops\.yaml` a la regla de sops que imprime (+ test).
- **H11**: README dice que la clave de la CA usa la misma clave age (no es «offline»).
- La tarea «Exigir TLS verificable a los lectores del registro» va al final de validar.yml, como pide el plan: con el
  portal sin `secretos_archivos.app` y su CA en sops, antes salta el chequeo de multilínea (por eso el test quita la CA
  de sops en ese caso).
- Tests existentes ajustados por consecuencia directa: `isla-portal-tunel` (secretos de prueba reales para los PEM),
  `isla-calify` y `islas` (idem; el portal mínimo lleva verify-full y la CA), `hefesto-islas` (la comparación con
  a318168 quita lo que este plan agregó a portal y control), y los dos `docs/islas-portal-*-ejemplo.yml` (llevan el
  mismo env y `secretos_archivos.app` que `islas/portal.yml`). Ninguna aserción se quitó.
- `plan.md` aparece modificado en el árbol desde antes de empezar (no lo toqué ni lo commiteé).

## Pendiente real
- Nada de esto se probó contra un Postgres real con TLS ni contra Contabo (el plan lo prohíbe): el contrato con
  hefesto-registro y hefesto-portal está sin ejecutar.
- Para el PR: la primera línea del cuerpo debe decir que tras el merge ningún `make apply` de islas pasa hasta correr
  `registro-tls-ca` y `registro-tls-emitir` (H8).
