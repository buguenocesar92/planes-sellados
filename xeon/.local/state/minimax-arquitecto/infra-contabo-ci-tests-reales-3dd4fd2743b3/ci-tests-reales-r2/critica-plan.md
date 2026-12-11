**Crítica del plan `ci-tests-reales-r2`**

El arreglo del r2 es correcto. El bloqueo del carril anterior contaba 25 guardas reales más la sonda, que suman 26 (`.superpowers/minimax/ci-tests-reales/bloqueo.md:13-15`), y la exclusión de `tests/ci-tests-reales.bats` en el plan, líneas 101-105, lo deja en 25. Lo demás que comprobé también cuadra con el código:

- `roles/borde/defaults/main.yml:20-21` tiene las claves que lee `yq`.
- `roles/islas/defaults/main.yml:215` lleva exactamente dos espacios delante de la cloudflared, así que el `grep -qx "  $cf"` funciona.
- Las asignaciones de imagen están donde dice el plan: `borde.bats:11`, `islas.bats:1245,1324`, `islas-ip-cliente.bats:15`, `portal-tunel-compose.bats:13`, `vpn-acceso-caddy.bats:12`, `islas-admin-vpn.bats:10` e `islas-cloudflared.bats:10`.
- Ninguna guarda se llama dentro de `run`, de un `if` ni de una sustitución de comando. Todas son comandos sueltos, en `setup()` o en helpers como `con_caddy`, así que el `return 1` sí hace fallar el test.
- `make test` es `bats tests/` (`Makefile:97`), que en GitHub sale en formato TAP, como esperan las comprobaciones del log del Final.
- Las líneas nuevas de `ci.yml` miden 112 y 108 columnas, bajo el tope de 120.

Objeciones:

1. **La comprobación del diff de la Tarea 1 tiene un hueco (plan:126).** `sort | uniq -u` borra toda línea que aparezca dos o más veces. Si el constructor agrega dos líneas `+` idénticas y quita dos líneas que no son guardas, ambas desaparecen de la salida. El conteo `-`/`+` sigue igual y la comprobación pasa. Además, `^[-+][^-+]` no ve líneas `+` vacías.
   **Corrección:** reemplazar las dos subcomprobaciones por una igualdad exacta de conjuntos con repetición:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 1 'diff <(git diff -U0 HEAD -- tests/*.bats | grep -vE "^(---|\+\+\+) " | grep "^-" | sed -E "s/^-(.*)skip \"/\1saltar_o_fallar \"/" | sort) <(git diff -U0 HEAD -- tests/*.bats | grep -vE "^(---|\+\+\+) " | grep "^+" | sed "s/^+//" | sort)'`
   El slug r2 es nuevo, así que el cambio de cadena no deja pares viejos en rojo.

2. **Una comprobación del paso 4 del encabezado no prueba nada (plan:13).** `git diff --quiet -- tests/ci-tests-reales.bats` siempre sale 0, porque ese archivo no tiene seguimiento.
   **Corrección:** reemplazarla por `test "$(git status --porcelain -- tests/ci-tests-reales.bats)" = "?? tests/ci-tests-reales.bats" && ! grep -q 'ci-tests-reales.bats' "$P"`, con `P` definido en la misma línea.

3. **Nada impide cambiar `ci.yml` fuera de lo agregado (Tarea 2).** «Fuera de alcance» prohíbe tocar otras cosas, pero ningún comando lo verifica. El constructor podría tocar `timeout-minutes` (dentro de 60–85, `tests/runners-ci.bats:85-86`), otro paso o el job `lint`, y `runners-ci.bats` y `yamllint` seguirían en verde.
   **Corrección:** tras el verde de la Tarea 2, agregar:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r2 2 'test "$(git diff HEAD -- .github/workflows/ci.yml | grep -c "^-[^-]")" -eq 0 && test -z "$(git diff --name-only HEAD | grep -vxE "\.github/workflows/ci\.yml|tests/ci-tests-reales\.bats")"'`
   Si sale distinto de 0: bloqueo.md y PARA.

4. **La precondición de `yamllint` 1.38.0 no está demostrada (plan:226-227).** No hay `yamllint` en `~/.local/bin`, `/usr/bin` ni `/usr/local/bin`. El comando depende de que esté en otra parte del `$PATH` de la sesión, y no pude ubicarlo. Si no aparece, el verde de la Tarea 2 no se puede lograr y el carril se bloquea igual que el r1.
   **Corrección:** antes de sellar, el arquitecto corre `command -v yamllint && yamllint --version` y anota la ruta en el Diagnóstico. Si no está, el plan da la instalación fijada (`pipx install yamllint==1.38.0`) como paso previo de la Tarea 2.

5. **Una comprobación positiva del log también acepta un `not ok` (Final, paso 4, plan:250).** `[[:space:]]ok [0-9]+ imagen real:…` también calza con `not ok 12 imagen real:…`. Hoy lo tapa el `! grep 'not ok'` de la misma cadena, pero si alguien quita esa parte, la comprobación aprobaría un fallo.
   **Corrección:** anclarla como `grep -qE '[[:space:]](^|[^t])ok|[^o]ok'`, o más simple `grep -qE '(^|[[:space:]])ok [0-9]+ imagen real: lee el token del archivo' <<<"$L" && ! grep -qE 'not ok [0-9]+ imagen real:' <<<"$L"`. Lo mismo para «plantilla sitios».

6. **Riesgo no previsto en el reparto de fallos del Final (plan:154).** `modprobe -a` falla entero si un solo módulo (`xt_owner`, `xt_comment`, `ipt_REJECT`…) no viene en el kernel `linux-azure` del runner. Hoy el plan lo clasificaría como «el paso Preparar terminó en failure» y abriría un r3 sin dato.
   **Corrección:** agregar antes del `modprobe` una línea `for m in nft_compat ip_tables xt_owner xt_conntrack xt_addrtype xt_comment xt_tcpudp ipt_REJECT; do modinfo -n "$m" >/dev/null 2>&1 || echo "falta módulo: $m"; done`, que no corta el paso, y mencionarla en el reparto de fallos para que el r3 cite qué módulo faltó. También hay que ajustar el test literal de la Tarea 2: la línea `tail -n1` no cambia, pero la regex `docker pull` sigue igual.

CRITICA: OBJECIONES
