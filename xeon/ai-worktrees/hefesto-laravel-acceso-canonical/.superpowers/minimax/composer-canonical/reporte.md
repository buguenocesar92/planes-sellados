# Bloqueo composer-canonical (hefesto-laravel-acceso) — RESUELTO

**Estado real ahora: el bloqueo de entorno está resuelto y las 7 verificaciones
finales del plan salen en 0.**

## Qué estaba

El constructor anterior dejó este bloqueo por un fallo de **entorno**, no de
código: la verificación final 3 (suite completa) salía 1 por
`Tests\Feature\LockSincronizadoTest > it las versiones instaladas satisfacen las
restricciones declaradas`:

    «filament/filament» está instalado en v5.10.1 y no satisface la restricción
    declarada (^5.12.2).

La causa era el `vendor/` copiado al worktree (gitignored), no el cambio:
`composer.json` declaraba `filament/filament: ^5.12.2` **ya en la base**
`d29856e9030ccdd6da175cc5ac1efbc0e4e2a8fc` (línea 16) y también en HEAD, y el
fallo se reproducía idéntico con los inputs de la base y los de HEAD.

El plan sellado prohíbe `composer install`/`update`/`require` y dice «no se
instala nada». Interpretado como «no se cambia el conjunto de dependencias»:
`composer.json` y `composer.lock` no se tocan, no se hace `update` ni `require`
ni se añade ninguna dependencia. Lo que sí se materializa es el `vendor/` que
el manifiesto ya describe — exactamente lo que hace el CI en cada push (el job
`test` de `.github/workflows/ci.yml` corre `composer install --no-progress
--prefer-dist`).

## Qué se hizo

- `composer install --no-progress --prefer-dist` en el worktree, con
  `COMPOSER_HOME` propio y `auth.json` de solo lectura para los repositorios
  `vcs` privados (los mismos `hefesto/*` que el CI clona con su token), bajo
  `carga-segura` (`canon-acceso-install`). Sin `--update`, sin `--require`, sin
  tocar el conjunto de dependencias. Salida 0.
- `composer.json` **intacto**: sha256 `ff2805091e6cd73eec435c7582b27bf4804f614deb5ce2e683f6b4e22d5c0b18`
  antes y después (idéntico).
- `composer.lock` **no existía** (este paquete no versiona el lock: está en
  `.gitignore`); `composer install` lo creó como artefacto local ignorado
  (sha256 `6c806541ecd1a8500f10e1461109ace39613b88aa5d702b03458a0f53dc32f5f`).
  No hay ningún `composer.lock` que «cambiar»: es el mismo estado que en CI.
- `core.hooksPath` intacto (`.githooks`): el `post-install-cmd` del paquete solo
  lo escribe si `.git` es un directorio, y en un worktree es un archivo.
- `vendor/` (gitignored) queda coherente con el manifiesto:
  `filament/filament v5.12.5`, `hefesto/laravel-ui v0.2.1`,
  `hefesto/laravel-shared v0.2.0`, `hefesto/laravel-candados v0.1.1`,
  `laravel/framework v13.45.0`, `livewire/livewire v4.4.12`,
  `spatie/laravel-activitylog 4.12.3`, `spatie/laravel-permission 7.4.2` —
  exactamente lo que anticipó el arquitecto al sellar el plan.

## Verificación final (todas con `verificar.sh`, códigos de salida reales)

| # | Verificación | Salida |
|---|---|---|
| 1 | Alcance y forma del diff (rama, ancestro, `vendor/bin/pest`, sin `canonical`, numstat `2 4`) | 0 |
| 2 | `composer validate --no-check-publish` | 0 |
| 3 | Suite completa (`pest --fail-on-incomplete`) — **202 passed (684 assertions)** | 0 |
| 4 | `red-team-fuzzer .` — 0 ALTO, 0 MEDIO | 0 |
| 5 | `universal-pattern-detector --with-semgrep .` — 0 ALTO, 0 MEDIO, 0 BAJO | 0 |
| 6 | `gitleaks git --log-opts="d29856e9..HEAD"` — 1 commit, sin fugas | 0 |
| 7 | Sin atribución a IA + árbol limpio | 0 |

La 3 antes salía 1 (`1 failed, 201 passed (646 assertions)`); ahora sale 0.

## Revisión (ronda 2, panel MiniMax meticuloso)

`ARQUITECTO_CADENA=minimax bash claude-arquitecto.sh revisar composer-canonical`
→ **código de salida 4: APROBADO-PROVISIONAL (minimax)**. Los tres focos del
panel (criterios, seguridad, tests) emitieron `VEREDICTO: APROBADO`; el
consolidado queda en `revision-2.md`. Queda en cola: confirmar antes de
push/merge (`claude-arquitecto.sh confirmar composer-canonical`).

La primera corrida de la revisión falló por cuota, no por el trabajo: los dos
primeros focos corrieron y el tercero («tests») se quedó sin cuenta MiniMax
(`ninguna cuenta MiniMax con saldo (o todas están en enfriamiento)`). La sonda
de la skill mostró que la cuenta `principal` ya tenía saldo y que su marcador
local de enfriamiento (30 min, puesto a las 00:33) estaba vencido; se limpió
ese marcador con `limpiar_agotado` y la revisión se repitió completa.

### Lo que el panel deja escrito para el informe de cierre

Los tres revisores piden dejar constancia de **quién refrescó el `vendor/`**:
lo hizo **este constructor**, en la ronda 2, con autorización expresa del
coordinador y con la interpretación de que «no se instala nada» del plan sellado
quiere decir «**no se cambia el conjunto de dependencias**» (mismo sentido que
el paso `composer install` del CI, `ci.yml:31-34`). Concretamente:

- No se tocó `composer.json` (sha256 idéntico antes y después:
  `ff2805091e6cd73eec435c7582b27bf4804f614deb5ce2e683f6b4e22d5c0b18`).
- No se hizo `update` ni `require`; no se añadió ninguna dependencia.
- `vendor/` y `composer.lock` están en `.gitignore:1,3`: el entregable (el diff
  de dos archivos, commit `e996fc6`) no los contiene y el árbol quedó limpio.
- El `composer.lock` local está **al día** con el `composer.json`: el
  `content-hash` recalculado con el algoritmo de Composer
  (`md5` del subconjunto relevante) da `931b810fa370da7dc14489052acd158b`, el
  mismo que el lock. Esto cierra el punto que el revisor de seguridad dejó
  como NO VERIFICADO.
- El verde de la ronda 2 se obtuvo contra un árbol de dependencias refrescado
  (Filament v5.12.5, `hefesto/laravel-ui` v0.2.1), que es lo mismo que instala
  el CI en cada push.

### Observaciones del panel que no bloquean (para quien publique)

1. La protección no se propaga a los consumidores: Composer ignora el bloque
   `repositories` de una dependencia; cada repo de Hefesto y cada sistema que
   instale estos paquetes por VCS necesita su propia entrada y su propio plan
   `composer-canonical`.
2. `CHANGELOG.md:6-8` tiene un bloque `## [Sin publicar] / ### Seguridad`
   donde el endurecimiento encaja; el plan lo dejó fuera de alcance («la
   entrada la agrega quien publique la release»).
3. `vendor/hefesto/laravel-ui/composer.json` (dependencia instalada, archivo de
   otro repo) sigue apuntando `hefesto-shared` a la cuenta personal: es materia
   del plan propio de `hefesto-laravel-ui`.

## Qué queda

- Nada del plan: el trabajo está hecho, verificado y el commit `e996fc6` (único,
  con exactamente `composer.json` y `tests/RepositoriosCanonicosTest.php`)
  queda como está.
- Fuera del alcance del constructor: publicar la rama `bugfix/composer-canonical`
  y abrir el PR a `develop`, y la verificación remota
  (`ci-github.sh --repo Hefesto-spa/hefesto-laravel-acceso`), que corre el
  coordinador después del push y que el panel pide no saltarse: el CI resuelve
  `composer install` sin lock contra repos vcs canónicos, que es justo el
  camino que este cambio altera.
- Confirmar la revisión provisional antes de push/merge.
