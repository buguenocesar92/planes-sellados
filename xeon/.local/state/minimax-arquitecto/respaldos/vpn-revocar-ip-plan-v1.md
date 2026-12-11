# Plan `vpn-revocar-ip`: una IP de un par retirado no se reutiliza y la baja actualiza las reglas por IP

Repo `infra-contabo`. Rama `feature/claude-vpn-revocar-ip`, base `a514b72` (integración con `vpn-auditoria-fixes`).
Nada se aplica a un servidor.

Reglas: tests primero (`verificar.sh --rojo`), commit por tarea con `git commit --only -- <rutas>`, español, sin
atribución a IA. Prohibido SSH, playbooks contra servidores, `sops -d` del archivo real, tocar `wireguard/peers/*` reales,
`group_vars/*/vpn.yml`, `secretos.sops.yaml` o la skill. Rutas absolutas en los `cd`.

## Diagnóstico

Hallazgo MEDIO de la revisión de seguridad del push de #53, comprobado leyendo el código:

- `Makefile` (`peer:` y `revocar:`) aplica solo `TAGS=wireguard`. Las reglas del modelo por isla (`VPN-PARES` en
  `roles/firewall/templates/vpn-pares.rules.j2`, `DOCKER-USER` en `docker-user.rules.j2:15-22`, y los filtros
  `remote_ip` del borde en `roles/islas/templates/*.caddy.j2`) se escriben **por IP** desde `vpn_acceso_ips_admin`,
  `vpn_acceso_ips_borde` y `vpn_acceso_ips_por_isla` (`roles/vpn_acceso/defaults/main.yml:18-60`), y solo cambian al
  aplicar `vpn_acceso,firewall,islas`.
- `scripts/wg-peer-revoke.sh:18` borra `<nombre>.yml` y su PSK sin dejar rastro de la IP; `scripts/wg-peer-add.sh:34`
  solo rechaza una IP que esté en un `*.yml` vivo. Así, tras `make revocar PEER=admin-viejo` y
  `make peer PEER=nuevo IP=<la misma>`, el par nuevo entra al servidor (wireguard sí se aplica) con las reglas por IP
  del retirado (p. ej. administrador = todo) hasta la siguiente corrida de firewall/islas.
- Explotabilidad: requiere `vpn_acceso_activo: true` (hoy `false`, `group_vars/contabo/vpn.yml:4`) y que el operador
  reutilice la IP. Las conexiones abiertas del retirado NO siguen útiles: `wg syncconf` quita su clave y WireGuard no
  acepta paquetes suyos; aun así el corte de conntrack (`roles/firewall/tasks/main.yml:315-326`) solo recorre pares
  vivos, no los retirados.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: un archivo de IPs retiradas, una comprobación más en un script y
  una condición en dos targets de make; ningún patrón del catálogo (https://refactoring.guru/design-patterns/catalog) aplica.

## Tarea 1: las IPs retiradas quedan registradas y no se reasignan

Archivos: `scripts/wg-peer-revoke.sh`, `scripts/wg-peer-add.sh`, `tests/wg-scripts.bats`.

- `wg-peer-revoke.sh`: antes de borrar, lee `ip:` de `<nombre>.yml` y añade una línea `<ip> <nombre> <AAAA-MM-DD>` a
  `$PEERS/retiradas.txt` (lo crea si no existe, 0644; nunca escribe claves). El mensaje final recuerda aplicar
  también `vpn_acceso,firewall,islas` si el modelo por isla está encendido.
- `wg-peer-add.sh`: rechaza (salida ≠ 0, mensaje que contenga `retirada`) una IP cuyo primer campo aparezca en
  `$PEERS/retiradas.txt`. No hay opción para saltárselo (hay 253 IPs).
- `retiradas.txt` no termina en `.yml`: el rol wireguard y `vpn_acceso_peers` (glob `*.yml`) no lo leen.

Tests nuevos en `tests/wg-scripts.bats` (mismo `setup` con `preparar_repo`):

```bash
@test "baja: deja la IP del par en retiradas.txt sin ninguna clave" {
  "$REPO/scripts/wg-peer-add.sh" viejo 10.77.0.20
  run "$REPO/scripts/wg-peer-revoke.sh" viejo
  [ "$status" -eq 0 ]
  grep -qE '^10\.77\.0\.20 viejo [0-9]{4}-[0-9]{2}-[0-9]{2}$' "$REPO/wireguard/peers/retiradas.txt"
  ! grep -qiE 'PUB-|PSK|clave' "$REPO/wireguard/peers/retiradas.txt"
  [[ "$output" == *vpn_acceso* ]]
}

@test "alta: rechaza la IP de un par retirado aunque ya no exista su .yml" {
  "$REPO/scripts/wg-peer-add.sh" viejo 10.77.0.20
  "$REPO/scripts/wg-peer-revoke.sh" viejo
  run "$REPO/scripts/wg-peer-add.sh" nuevo 10.77.0.20
  [ "$status" -ne 0 ]
  [[ "$output" == *retirada* ]]
  [ ! -e "$REPO/wireguard/peers/nuevo.yml" ]
  run "$REPO/scripts/wg-peer-add.sh" nuevo 10.77.0.21
  [ "$status" -eq 0 ]
}
```

Verificación: `bats tests/wg-scripts.bats && shellcheck scripts/wg-peer-add.sh scripts/wg-peer-revoke.sh` → sin `not ok`, sin salida.

## Tarea 2: `make peer` y `make revocar` actualizan las reglas por IP cuando el modelo está encendido; conntrack corta también a los retirados

Archivos: `Makefile`, `roles/vpn_acceso/defaults/main.yml`, `roles/firewall/tasks/main.yml`, `tests/vpn-acceso-operacion.bats`.

- `Makefile`: en `peer:` y `revocar:`, después de `apply TAGS=wireguard`, si `group_vars/$(SERVIDOR)/vpn.yml` contiene
  una línea `vpn_acceso_activo: true` (con `grep -qE '^vpn_acceso_activo:[[:space:]]*true'`), corre
  `$(MAKE) apply TAGS=vpn_acceso,firewall,islas VIA=$(VIA)` y luego `$(MAKE) confirmar VIA=$(VIA)`; si no, no hace nada más.
- `roles/vpn_acceso/defaults/main.yml`: derivado nuevo `vpn_acceso_ips_retiradas` (lista de IPs, primer campo de cada
  línea de `{{ vpn_acceso_peers_dir }}/retiradas.txt`; lista vacía si el archivo no existe — `lookup('ansible.builtin.file', …, errors='ignore')` o `fileglob`).
- `roles/firewall/tasks/main.yml:318-320`: el loop del corte de conntrack incluye también `vpn_acceso_ips_retiradas`
  (sin duplicados, sin los administradores vivos).

Tests (en `tests/vpn-acceso-operacion.bats`, reutilizando sus ayudantes):

1. `make -n revocar PEER=x` con un `group_vars/contabo/vpn.yml` de prueba en `true` lista `TAGS=vpn_acceso,firewall,islas`
   y `confirmar`; con `false`, no los lista (usa un repo temporal o `-C` sobre una copia, nunca el vpn.yml real).
2. Lo mismo para `make -n peer PEER=x IP=10.77.0.30`.
3. Renderizar `vpn_acceso_ips_retiradas` con un `retiradas.txt` de prueba (`10.77.0.20 viejo 2026-11-21`) da
   `['10.77.0.20']`, y sin archivo da `[]`.
4. El loop del corte (leído de `roles/firewall/tasks/main.yml` con `python3 -c 'import yaml…'` por nombre de tarea)
   menciona `vpn_acceso_ips_retiradas`.

Verificación: `bats tests/vpn-acceso-operacion.bats tests/vpn-acceso.bats tests/wg-scripts.bats tests/estructura.bats tests/multi-servidor.bats`
→ sin `not ok`.

## Verificación final

```bash
bats tests/
yamllint -s .
ansible-lint
make shellcheck
ansible-playbook --syntax-check playbooks/site.yml
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Todo con salida 0 (`bats` sin `not ok`).

## Fuera de alcance

- Encender `vpn_acceso_activo`, tocar los pares reales o `group_vars/contabo/vpn.yml`.
- Regenerar las cadenas desde el rol wireguard (se prefiere aplicar los tres roles, que ya saben escribirlas).
- Ejecutar contra un servidor.

PLAN_LISTO
