# hefesto-arcop-open-gen-auditor — cierre 6-dic-2026 (BLOQUEADO: repo archivado)

## Estado inicial
- El repo está **ARCHIVADO** en GitHub (`archived: true`), o sea de solo lectura.
- Ramas remotas: `main` = `develop` = `5a592b7` (PR #3, 4-nov). La línea `plan/hefesto-arcop-open-gen-auditor`
  (`082e83e`, «chore: publica cambios locales pendientes») está **1 commit por delante de `develop` y sin PR**:
  el gate de la organización rechaza el prefijo `plan/`.
- El trabajo ya escrito y listo para publicar está en local:
  - `feature/hefesto-arcop-open-gen-auditor` = `47b7714` (= `082e83e` + el lock parcheado), en el worktree
    `~/ai-worktrees/arcop-b-plan` (el nombre ya es el que acepta el gate).
  - Verificado por el carril anterior: Pint `passed`, PHPStan nivel 8 `[OK] No errors`, Pest 100 pruebas
    (1 saltada) y `composer audit --no-dev` en verde.
- Marcador de sesión colgado del carril anterior (`pid 2058201`, ya muerto).

## Qué hice
1. **Verifiqué el bloqueo con el error literal** (no de memoria):
   ```
   $ cd ~/ai-worktrees/arcop-b-plan && git push origin feature/hefesto-arcop-open-gen-auditor
   ERROR: This repository was archived so it is read-only.
   fatal: No se pudo leer del repositorio remoto.
   Por favor asegúrate de que tengas los permisos de acceso correctos
   y que el repositorio exista.
   ```
   No se puede publicar una rama, abrir un PR, fusionar, liberar ni etiquetar.
2. **No desarchivé**, porque el archivado es una decisión escrita del dueño, no un accidente:
   - `~/Dev/reports/personal/auditoria-hefesto-hefesto-arcop-open-gen-auditor-20261201.md` (1-dic): «Es una copia,
     y no la vigente» — le faltan el puente firmado, el ciclo de remediación y los consentimientos de ARCOP, que sí
     están en `arcop-open-gen-auditor-sistema-completo»; «Arreglo sugerido: **archivar este repo** y usar
     `-sistema-completo`»; además arrastra el hallazgo HA-1 (cualquier `owner`/`security` puede cerrar un hallazgo
     como «resuelto» sin reescaneo ni segunda persona, y el PDF firmado lo certifica).
   - `~/Dev/reports/personal/migracion-hefesto-spa-inventario.md`: «1 archivado: hefesto-arcop-open-gen-auditor».
   - `~/Dev/reports/personal/hefesto-plan-open-source-20261201.md` (decisión de César, 1-dic de noche):
     «`hefesto-arcop-open-gen-auditor`: archivado».
   - `~/Dev/reports/personal/hefesto-cierre-5dic.md`: la gemela vigente la está cerrando otro carril.
3. **Comprobé que el gemelo vigente no necesita nada de esta copia**: `Hefesto-spa/arcop-open-gen-auditor-sistema-completo`
   está **sin archivar** y su CI está **verde** (`CI | develop | a6d3d406 | success`, 6-dic 02:23Z). El arreglo del lock
   que quedó en local aquí (`47b7714`) ya no hace falta allí.
4. Dejé la rama local lista (`feature/hefesto-arcop-open-gen-auditor` en `47b7714`) y **no borré ninguna rama**.

## Resultado
- **PR**: no se pudo abrir (repositorio de solo lectura).
- **Merge a `develop` / release a `main`**: no aplican.
- **Tag**: no aplica.
- **Ramas sin fusionar que siguen en el remoto** (ajenas a este encargo, y tampoco publicables por el
  archivado): `bugfix/claude-sin-muni` (PR #4, borrador), `feature/adopcion-shared-1` (PR #5, borrador),
  `dependabot/github_actions/develop/actions-640176b5ab` (PR #6), `feature/mavis-gate-secretos-…`.
  `bugfix/body-parser-20261029` (la de otro carril) ya está fusionada en `main` (PR #1).

## Qué quedó a medias
- Todo el contenido de `082e83e` sigue **sin publicar como PR**: docs de identidad del paquete, del cotejo con el
  gemelo y de productos, `phpstan.neon` con Larastan, `pint.json`, `composer.lock` versionado, los arreglos de los
  tres controladores (tipo `Route` para PHPStan 8) y cinco pruebas nuevas (CSP con nonce, el SQL de RLS
  versionado, entorno verificable, guía de productos, identidad del paquete). Todo verificado en local.
- **Causa única, fuera del código: el repo está archivado.** Si César quiere republicarlo, basta una línea:
  ```
  gh api -X PATCH repos/Hefesto-spa/hefesto-arcop-open-gen-auditor -F archived=false
  git -C ~/ai-worktrees/arcop-b-plan push origin feature/hefesto-arcop-open-gen-auditor
  gh pr create -R Hefesto-spa/hefesto-arcop-open-gen-auditor --base develop \
      --head feature/hefesto-arcop-open-gen-auditor --title "..." --body "..."
  ```
  Con el lock ya parcheado, la CI (`Pint + PHPStan + Pest` y `composer audit --no-dev`) debería quedar en verde.
  **Aviso**: republicarlo deja vivo un gemelo con el hallazgo HA-1 y duplica la superficie de mantenimiento; la
  vía recomendada sigue siendo portar el arreglo de `AccionesController.php` a `-sistema-completo` (la gemela
  vigente ya lo trae resuelto) y dejar este repo archivado.

---

## Cierre de PRs en borrador, 6-dic-2026 (tarde)

- **#4 «El paquete deja laravel-muni-shared por hefesto/laravel-shared y su CI va al Xeon» → (d)/entorno, queda en borrador.** El código está completo según su plan (suite local verde según el PR), pero la CI no puede pasar por el entorno. Error literal (run 45206805101): `Failed to execute git clone --mirror -- https://:***@github.com/buguenocesar92/hefesto-laravel-shared.git`. El repo **no tiene el secreto `HEFESTO_READ_TOKEN`**: `gh secret list` sale vacío y solo existe la variable `RUNNER_CI`. Además, la última corrida de CI (dependabot, run 46120155256) lleva más de 49 h en `queued`: ningún runner con la etiqueta de `RUNNER_CI` toma trabajos de este repo. **Acción humana**: cargar `HEFESTO_READ_TOKEN` (solo lectura de `hefesto-laravel-shared`) y dar acceso al runner del Xeon a este repo. No se forzó.
- **#5 «Adoptar hefesto/laravel-shared 1.0 (sobre #4)» → (d)/dependencia, queda en borrador.** Pide `^1.0`, pero `hefesto-laravel-shared` solo tiene los tags `v0.1.0` y `v0.2.0`, y su PR de la 1.0 (buguenocesar92/hefesto-laravel-shared#7) sigue abierto y sin fusionar. Composer no puede resolverlo hasta que exista el tag. Va además después del #4.
