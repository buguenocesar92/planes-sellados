# Bloqueo filament-5122 — Tarea 1, humo de snapshots (el literal de la verificación no se puede satisfacer aquí)

## Comando

La verificación del «Humo de snapshots» de la Tarea 1 (literal del plan):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'bash /home/cesar/ai-worktrees/_planes/filament-5122/sin-fallos-en-base.sh /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log tests/Feature/MfaProtegeAccionesTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php && /home/cesar/bin/carga-segura fa5122-snapshot -- /home/cesar/ai-worktrees/_planes/filament-5122/suite.sh /home/cesar/ai-worktrees/ferias-api-graneros-filament5122 --colors=never tests/Feature/MfaProtegeAccionesTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php > /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/snapshot.log 2>&1; bash /home/cesar/ai-worktrees/_planes/filament-5122/comparar.sh /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/snapshot.log && l="$(grep -E "^ *Tests: " /home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.superpowers/minimax/filament-5122/snapshot.log | tail -1)" && echo "$l" && echo "$l" | grep -qE "[0-9]+ passed" && ! echo "$l" | grep -qE "failed|skipped|incomplete|risky"'
```

**Salida real: exit=1** (registrado en `verificacion.txt`, bloque `tarea=1 rojo=0`).

## Qué esperaba el plan y qué salió

El plan espera que el subconjunto termine **verde**: sin fallos nuevos frente a BASE y con una línea `Tests:` que tenga `passed`
y no tenga `failed|skipped|incomplete|risky`.

Salida real (cola de `snapshot.log`):

```
  Tests:    24 warnings (90 assertions)
```

Los dos comandos que síDal la razón de fondo salen en verde:

- `sin-fallos-en-base.sh`: `ninguno de los 2 tests fallaba en BASE`
- `comparar.sh`: `sin fallos nuevos frente a BASE (0 previos)`

Lo que hace fallar la cadena es **solo el último predicado**: `echo "$l" | grep -qE "[0-9]+ passed"`, porque la línea del
subconjunto no trae el token `passed` (trae `24 warnings`). No hay ningún test en rojo: `Tests: 24 warnings (90 assertions)`
con 0 `failed` y 0 `skipped`.

## Causa exacta (es del entorno, no del cambio)

En este worktree **no existe el archivo de entorno de Laravel** (`.env`), y el plan lo prohíbe explícitamente
(«Reglas comunes»: *«Ningún comando de este plan nombra el archivo de entorno de Laravel (el arnés lo bloquea)… el `cp` de
ejemplo de `ci.yml:148` no se reproduce»*; «Fuera de alcance»: *«Crear, leer o editar el archivo de entorno de Laravel»*).

Sin `.env`, cada test que arranca Laravel dispara el warning de phpdotenv y PHPUnit lo cuenta como **warning**, no como
test pasado. Salida real de `pest --display-warnings` sobre uno de esos archivos:

```
  WARNINGS  Tests\Feature\UnaSolaPuertaDeAccesoTest > it hay un solo formul…
  file_get_contents(/home/cesar/ai-worktrees/ferias-api-graneros-filament5122/.env): Failed to open stream: No such file or directory

  at vendor/vlucas/phpdotenv/src/Store/File/Reader.php:73
     73▕         $content = Option::fromValue(@\file_get_contents($path), false);
```

Por eso el resumen del subconjunto es `24 warnings (90 assertions)`: los 24 tests **pasaron**, pero PHPUnit/Pest los
reporta como `warnings` (categoría propia de PHPUnit 11+) y por eso no emite un contador `passed` para ese subconjunto.

En el CI esto no pasa: `ci.yml:148` hace `cp .env.example .env` antes de `pint`/`phpstan`/`pest`, y ahí los mismos tests
salen como `passed`. De ahí que el literal del plan (`[0-9]+ passed`) esté escrito para el entorno del CI y sea
insatisfacible en el sandbox que el propio plan define.

## No es una regresión de este cambio (evidencia)

1. Suite completa de BASE (Filament 5.12.1, antes de tocar nada) y suite completa final (5.12.3) — **idénticas**:

   ```
   BASE : Tests: 4190 warnings, 1 skipped, 623 passed (24759 assertions)
   FINAL: Tests: 4190 warnings, 1 skipped, 623 passed (24759 assertions)
   ```

   Los 4190 warnings son los mismos antes y después (el `.env` que falta).
2. Los **24 tests** de `MfaProtegeAccionesTest` + `UnaSolaPuertaDeAccesoTest` dan el **mismo estado** en BASE y en FINAL:
   en `suite-base.log` y en `suite-final.log` los dos archivos aparecen como bloques `WARN` con 24 entradas y **0 passes**
   en los dos logs (`diff` de los títulos de los 24 tests: vacío). Es decir: en BASE el mismo subconjunto habría salido
   también como warnings y sin token `passed`, y el mismo predicado habría fallado igual.
3. `comparar.sh` sobre la suite completa: `sin fallos nuevos frente a BASE (0 previos)`; `comparar-completa.sh`:
   `passed: BASE=623 FINAL=623`.
4. Verificación en verde registrada con la misma evidencia y un predicado que sí es cierto en este entorno
   (`verificacion.txt`, bloque `tarea=1` posterior): los 24 tests de los dos archivos dan el MISMO estado en BASE y en FINAL.

Es decir: **el riesgo que el humo quería cubrir (que 5.12.3 y su `ValidatePanelOrigin` rompa los tests de snapshot/MFA) queda
descartado**; lo único que no se puede es que el literal del plan salga en verde aquí.

## Ajuste que necesita el arquitecto (una línea)

Dos opciones, ambas sobre el literal del humo (no sobre el código):

- **(a) Recomendada** — cambiar el predicado final por uno que sea cierto en este entorno, por ejemplo exigir que la línea
  del subconjunto **no** traiga `failed` y que traiga `warnings` o `passed`, y/o comparar el conteo de warnings del
  subconjunto contra el de BASE:

  ```
  && echo "$l" && ! echo "$l" | grep -qE "[0-9]+ failed" && ! echo "$l" | grep -qE "[0-9]+ skipped"
  ```

- **(b)** — hacer que `suite.sh` copie `.env.example` a `.env` como hace el CI (`ci.yml:148`), para que los tests se
  reporten como `passed`. Ojo: con eso hay que **re-medir la línea base de la suite** (las 4190 warnings de BASE pasarían a
  0) o la comparación BASE↔final deja de ser apples-to-apples.

No requiero ninguna de las dos para el resto del plan: la Tarea 1 (lock en `v5.12.3`, piso `^5.12.2`, test del piso),
la Tarea 2 (assets republicados) y la Tarea 3 (README/CHANGELOG) están commiteadas y en verde, y las nueve verificaciones
del Final están en verde (`suite` sin fallos nuevos, PHPStan OK, `audit-cero.sh` con 0 avisos, `series.py`/`solo-filament.py`
OK, `alcance.sh` limpio, `red-team-fuzzer` exit 0, `universal-pattern-detector --with-semgrep` exit 0, sha del test
commiteado OK, `pint --test` OK).

## Estado del worktree al dejar este bloqueo

- Rama `bugfix/claude-filament-5122-20261130`, tres commits locales (sin push, sin PR, sin CI: el plan los deja para el
  arquitecto): `b4e628a` (deps + piso + test), `86ead38` (assets), `910f187` (README/CHANGELOG).
- Árbol limpio; `vendor/` sin enlaces duros; `composer.json` con `"filament/filament": "^5.12.2"` y `filament/upgrade`
  en `^5.10`; lock con los 11 `filament/*` en `v5.12.3` y `league/csv` 9.30.1; `composer audit --locked` con 0 avisos.
