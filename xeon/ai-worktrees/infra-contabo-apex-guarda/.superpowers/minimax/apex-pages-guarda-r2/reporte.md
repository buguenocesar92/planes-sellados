# Reporte apex-pages-guarda-r2 (constructor)

Las tres tareas ya estaban implementadas en commits posteriores a la base 362eea5: c1796ef (T1), aee7e76 (T2) y
1995f41 (T3). Siguiendo el r2, no se reescribió código ni se hicieron commits nuevos: para cada tarea se dejó en el
árbol la versión de la base de sus archivos de implementación, se corrió el rojo con el comando literal, se
restauró con `git checkout HEAD -- …` y se corrió el verde. `git status` quedó limpio después de cada tarea (lo
único no versionado es este reporte). No hubo push, PR, stash, cambio de rama ni Docker.

## Archivos llevados a la base para cada rojo
- T1: `roles/islas/defaults/main.yml`, `roles/islas/tasks/validar.yml`, `roles/islas/templates/dns.json.j2`.
  Resultado: 7 tests en rojo (1, 2, 4, 6, 7, 13, 14) y exit=1.
- T2: `group_vars/contabo/vars.yml`, `roles/islas/defaults/main.yml`, `roles/islas/tasks/validar.yml`. Los
  ejemplos `docs/islas-portal-*-ejemplo.yml` se dejaron en HEAD porque los tests los usan como datos de entrada.
  Resultado: 13 tests en rojo (1, 2, 4, 6, 13, 14, 15, 16, 20, 23, 25, 93, 114) y exit=1.
- T3: `docs/URLS-Y-COMODIN.md`, `docs/dominio-hefesto-studio.md`. Resultado: tests 17 a 20 en rojo y exit=1.

## Tests que no dan rojo contra la base (y por qué)
- En T1, los tests 8 a 11 (escritores de DNS y control estático) pasan también contra la base. Es lo esperado: la base
  ya no tenía ningún escritor que mandara a Cloudflare `@`, el apex o `www` (`crear-hooks.sh` solo escribe `hooks`).
  Son pruebas de regresión, no de un cambio de comportamiento. El test 11 demuestra que el control sí detecta un POST
  con `"name":"@"` cuando aparece.
- Tests 3, 5 y 12 de T1 pasan contra la base porque comprueban que una configuración válida se acepta, y la base no
  tenía la guarda que la rechazara.

## Desvío del comando de T2 (anotado según el plan)
`tests/islas-rol.bats` no existe. El fallback del plan («los bats que muestre `ls tests/islas*.bats tests/isla-*.bats`»)
incluye bats de Docker real (`islas-aislamiento-docker`, `islas-admin-vpn`, `islas-ip-cliente`…). El anexo del
coordinador, que manda sobre el plan, prohíbe esos bats y limita lo local a los archivos que nombra la línea de
verificación. Por eso el comando registrado es el literal sin el archivo inexistente:
`~/bin/carga-segura apex-pages-guarda-t2 -- env PATH=/usr/bin:$PATH bats tests/apex-pages-guarda.bats tests/isla-portal-tunel.bats tests/islas.bats`.

## Skips del verde
- T2 (119 tests, 0 en rojo): 4 skips, todos declarados en el plan: 2 «firewall … netns» (`sin unshare de usuario y
  red en este equipo`) y 2 «Caddy real» de `tests/islas.bats` (`sin la imagen caddy:2.11.4-alpine en este equipo (no se descarga)`).
  El plan contaba 5 «Caddy real» porque en r1 se usó también `tests/borde.bats`. Aquí son 2 porque `borde.bats` no
  entra en el comando. Tampoco hay ningún skip fuera de los declarados.
- T1 y T3 (20 tests): sin skips. El plan esperaba 2 «Caddy real» en T3, pero `tests/apex-pages-guarda.bats` no tiene
  ninguno.

## Final
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO (13 archivos del diff contra 3f3bf55).
- `universal-pattern-detector --with-semgrep .`: 0 hallazgos, pero analizó **0 archivos**. Sus extensiones no
  cubren YAML, Jinja ni bats, así que este resultado no prueba nada sobre la rama.

## Lo que queda para el CI del PR
Suite bats completa (incluidos `borde.bats`, los «Caddy real» y los tests de netns), yamllint, ansible-lint,
`make shellcheck` y `make secretos`. Los tests se corrieron con `env PATH=/usr/bin:$PATH`, como dice el comando
literal del plan, o sea con el ansible-core de Debian (2.16.3) y no con el que fija el CI (2.21.4). Con ese PATH
pasaron igual.
