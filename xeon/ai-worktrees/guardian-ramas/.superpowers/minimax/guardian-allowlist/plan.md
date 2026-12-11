# Plan guardian-allowlist: falsos positivos de las 12 ramas de hefesto-scaffold, acotados por commit y ruta

Repo `buguenocesar92/scripts`, worktree `~/ai-worktrees/guardian-ramas`, rama `bugfix/claude-guardian-ramas` (la misma
del carril guardian-ramas; este slug va después y solo toca la allowlist). Entidad PERSONAL.

## Diagnóstico

- **Qué se bloqueó:** 12 pushes de ramas de `hefesto-scaffold`, por «secretos detectados». La lista está en
  `.superpowers/minimax/guardian-allowlist/ramas.txt`.
- **Reescaneo del 29-nov:** gitleaks 8.30.1 sobre `refs/heads/<rama> --not --remotes=origin`, con la allowlist vigente
  `strix-guard/allowlist/hefesto-scaffold.toml`. Da 27 hallazgos únicos en 7 commits, todos falsos positivos.
  Se clasificaron sin imprimir valores, por la forma del token y el contexto enmascarado:
  - **1167b9b, skills `seguridad-web` vendorizadas (Apache-2.0):**
    - 16 `curl-auth-header` y 4 `curl-auth-user` en SKILL.md: marcadores `Bearer USER_TOKEN` e `invalid_token_here`,
      una variable `$TOKEN_A` y URLs `target.example.com` sin credenciales.
    - `generic-api-key` en `scripts/process.py:282`: una muestra de código vulnerable dentro de un string `samples`.
  - **3bf22d1, `packages/hefesto-mobile-ui/tests/outbox-engine.test.ts:336`:** la cookie `XSRF-TOKEN` ficticia de un
    test unitario.
  - **58a9458, `packages/hefesto-php/tests/Declarativo/Sync/ReadmeSyncTest.php:43`:** la lista de textos esperados del
    README (un nombre de algoritmo y nombres de variables).
  - **73eee3e, 8968f97, b468743 y 6067e15, `tests/Generador/ObsidianSyncTest.php:282,289` y sus copias en
    `.superpowers/minimax/obsidian-*/`:** entradas sintéticas del sanitizador, con cadenas partidas a propósito para
    probar la redacción.
- **Formato del archivo:** la allowlist vigente usa `[allowlist]`. gitleaks 8.30.1 lo rechaza si convive con
  `[[allowlists]]` («[allowlist] is deprecated, it cannot be used alongside [[allowlists]]»), así que la entrada vieja
  pasa a `[[allowlists]]` sin cambiar sus dos valores exactos.
- **La propuesta, ya medida:** está en `.superpowers/minimax/guardian-allowlist/hefesto-scaffold.toml.txt` (sha256
  `16d1bf710948e5efc5193007634fda908a0511e72e2370225664831a821dc5b9`). Con ella:
  - las 12 ramas dan 0 hallazgos;
  - un commit nuevo con un token en la misma ruta `tests/Generador/ObsidianSyncTest.php` da 1 hallazgo. La condición
    `AND` (commit y ruta) no silencia la ruta en otros commits.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un archivo de configuración de gitleaks; no hay código que diseñar.

## Tarea 1: reemplazar la allowlist de hefesto-scaffold por la propuesta medida

Archivo: `strix-guard/allowlist/hefesto-scaffold.toml`.

Contenido exacto: el de `.superpowers/minimax/guardian-allowlist/hefesto-scaffold.toml.txt`, byte a byte (`cp`). No se
reformatea ni se añade nada: cada entrada está acotada por commit Y ruta, y un cambio de forma la puede ensanchar.

Test de aceptación: `strix-guard/tests/allowlist-hefesto-scaffold.bats`, nuevo y escrito primero. Contrato:
- **Carga:** gitleaks carga la allowlist. `gitleaks dir --no-banner --config <toml> <dir vacío>` sale 0 y su stderr
  no contiene `Failed to load config`.
- **Misma ruta, otro commit:** en un repo temporal, un commit con
  `tests/Generador/ObsidianSyncTest.php` que contiene `$api_key = "Qw7Rt9Zp3Lk8Mn2Vb6Xc4Hj1Gf5Ds0Ae";` da al menos 1
  hallazgo con esa config. Es un valor sintético de prueba, no una credencial.
- **Ruta distinta:** el mismo contenido en `src/Otro.php` da al menos 1 hallazgo.
- **Valores viejos:** las dos entradas de valor exacto vigentes, `sk_live_abc123` y `una-contrasena-larga-42`, siguen
  suprimidas. Un archivo `docs/x.md` que contiene `api_key = "sk_live_abc123"` no da hallazgos por esos valores.
- **Sin repos reales:** el test no lee `~/Dev/personal`. Todo pasa en `$BATS_TEST_TMPDIR`.

Verificación:
```bash
bash $S/verificar.sh guardian-allowlist 1 --rojo 'cd strix-guard && bats tests/allowlist-hefesto-scaffold.bats'
bash $S/verificar.sh guardian-allowlist 1 'cmp strix-guard/allowlist/hefesto-scaffold.toml .superpowers/minimax/guardian-allowlist/hefesto-scaffold.toml.txt && cd strix-guard && bats tests/allowlist-hefesto-scaffold.bats'
```

Verificación final:
```bash
bash $S/verificar.sh guardian-allowlist final 'cd ~/Dev/personal/hefesto-scaffold && while read -r b; do gitleaks git --redact --no-banner --exit-code 1 --config "$OLDPWD/strix-guard/allowlist/hefesto-scaffold.toml" --log-opts "refs/heads/$b --not --remotes=origin" . >/dev/null 2>&1 || { echo "con hallazgos: $b"; exit 1; }; done < "$OLDPWD/.superpowers/minimax/guardian-allowlist/ramas.txt"; echo "12 ramas sin hallazgos"'
bash $S/verificar.sh guardian-allowlist final 'red-team-fuzzer .'
bash $S/verificar.sh guardian-allowlist final 'universal-pattern-detector --with-semgrep .'
```

Criterios de aceptación:
- `cmp` sin diferencias;
- el bats en verde;
- las 12 ramas sin hallazgos;
- ningún valor real ni sintético nuevo en la allowlist (solo los dos valores exactos que ya estaban).

## Fuera de alcance

- Instalar la allowlist en el checkout vivo `~/Dev/scripts`, que pertenece a otras sesiones. Para republicar, el
  arquitecto apunta `STRIX_GUARD_ALLOWLIST_DIR` a esta allowlist revisada y lo deja escrito en el informe.
- Las allowlists de otros repos y cualquier cambio en `strix-guard/strix-guard`.

PLAN_LISTO
