# Plan root-curlrc: el curl de root (setup-php) también corta descargas congeladas

Worktree: `/home/cesar/ai-worktrees/ci-xeon-descargas-vm`. Rama: `feature/claude-descargas-vm-robustas` (PR #41).
Es un seguimiento del plan `descargas-vm`.

## Diagnóstico

- Lo medido en la VM de prueba el 1-dic (`~/.cache/vm-prueba-descargas/resultado-setup-php-1.txt`):
  - setup-php real tarda 239 s;
  - 174 s se van en `bash /tmp/install.sh self-hosted 8.5` (unix.sh:276 de setup-php `eb7c497`);
  - ese script baja PHP desde los releases de GitHub con `sudo curl -sL`.
- `curl_opts=(-sL)` (unix.sh:4) y `get()` (unix.sh:194 y :207) corren `sudo curl` sin timeout, sin speed-limit y sin reintentos.
- Con sudo, HOME es `/root`. Ese curl lee `/root/.curlrc` y NO el `~runner/.curlrc` que escribe
  `guest/provisionar.sh` (bloque `curlrc-ci-xeon`, llamada `escribir_curlrc /home/runner/.curlrc`).
- Si la imagen no trae PHP (por ejemplo, porque el horneado falló o un job pide otra versión), una descarga
  congelada ahí no tiene límite.
- Arreglo: escribir el mismo `.curlrc` también para root. `escribir_curlrc` ya existe y está probada
  (`tests/test-descargas-apt-curl.bats`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una llamada más a una función existente.

## Reglas para el constructor

- Trabaja solo en el worktree indicado, con slug `root-curlrc` y `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Copia el test exacto.
- Commit con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- Prohibido: sudo, VMs, ejecutar provisionar.sh, push y PR, tocar otros archivos.

## Tarea 1: `/root/.curlrc` en la imagen

**Archivos:**
- `guest/provisionar.sh`: inmediatamente después de la línea `chown runner:runner /home/runner/.curlrc`,
  agregar la línea exacta `escribir_curlrc /root/.curlrc`, con un comentario que diga por qué (setup-php
  descarga con `sudo curl`, que lee /root/.curlrc).
- `tests/test-root-curlrc.bats`: nuevo, copia exacta del test de abajo.
- `docs/imagen-dorada.md`: en la sección `## Descargas robustas (1-dic-2026)`, una viñeta que diga que el
  mismo `.curlrc` va también en `/root` y por qué.

**Test completo** (`tests/test-root-curlrc.bats`):

```bash
#!/usr/bin/env bats
# guest/provisionar.sh: el .curlrc también se escribe para root. setup-php descarga PHP con
# `sudo curl -sL` (sin timeout ni speed-limit) y, con sudo, curl lee /root/.curlrc, no el del
# runner. Medido el 1-dic-2026: 174 de 239 s de setup-php se van en esa descarga.
#   bats tests/test-root-curlrc.bats
bats_require_minimum_version 1.5.0

setup() {
  REPO="$(cd "$BATS_TEST_DIRNAME/.." && pwd)"
  SCRIPT="$REPO/guest/provisionar.sh"
}

@test "provisionar.sh escribe el .curlrc de root con la misma función" {
  grep -qx 'escribir_curlrc /root/.curlrc' "$SCRIPT"
}

@test "va después del .curlrc del runner y de su chown" {
  runner="$(grep -nx 'escribir_curlrc /home/runner/.curlrc' "$SCRIPT" | cut -d: -f1)"
  chown_linea="$(grep -nx 'chown runner:runner /home/runner/.curlrc' "$SCRIPT" | cut -d: -f1)"
  root_linea="$(grep -nx 'escribir_curlrc /root/.curlrc' "$SCRIPT" | cut -d: -f1)"
  [ -n "$runner" ] && [ -n "$chown_linea" ] && [ -n "$root_linea" ]
  [ "$runner" -lt "$root_linea" ]
  [ "$chown_linea" -lt "$root_linea" ]
}

@test "el .curlrc de root no queda con dueño runner" {
  run grep -nE 'chown[^#]*/root/\.curlrc' "$SCRIPT"
  [ "$status" -ne 0 ]
}

@test "la documentación lo menciona" {
  grep -q '/root/.curlrc' "$REPO/docs/imagen-dorada.md"
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh root-curlrc 1 --rojo 'bats tests/test-root-curlrc.bats'` sale ≠ 0.
- Verde: `bash $S/verificar.sh root-curlrc 1 'bats tests/test-root-curlrc.bats && bats tests/test-descargas-apt-curl.bats && shellcheck -S warning guest/provisionar.sh && bash -n guest/provisionar.sh'` sale 0.

**Criterios de aceptación:** los dos criterios de verificación de arriba, y un diff limitado a los tres archivos.

## Fuera de alcance

- Agregar `retry-all-errors` en root. Se mantiene el mismo contenido que el del runner, por simplicidad;
  speed-limit y speed-time son los que cortan el cuelgue.
- Cualquier otro cambio.

PLAN_LISTO
