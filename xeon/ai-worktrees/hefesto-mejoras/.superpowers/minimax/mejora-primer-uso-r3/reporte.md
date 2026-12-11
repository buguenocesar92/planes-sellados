# Reporte — mejora-primer-uso-r3

## Tarea 1

- SHA previo: `5ac20e13`.
- **M1** = `bd31624e` (merge de origin/feature/mejoras-nucleo-specs `2f50924e`).
  - Conflictos (`git diff --name-only --diff-filter=U`): `CHANGELOG.md`.
    Resolución: bajo `## Sin publicar`, la entrada local («Rendimiento: sesiones en Redis…») arriba y las del lado del PR
    a continuación, en su orden original y sin reordenar.
  - **Sin conflicto textual pero roto:** `phpstan.neon` se auto-fusionó con la clave `scanDirectories` duplicada (local
    agregó un bloque con Chile y Core para `conciliacion`; el PR agregó otro con Chile, Core, Crypto y StateMachine).
    El pre-commit (PHPStan) rechazó el cierre del merge: `Duplicated key 'scanDirectories' on line 67`. Resolución:
    se quitó el bloque local (sus dos rutas están en el del PR) y el comentario del PR pasa a decir
    «`pos` y `conciliacion` usan Chile y Core». El pre-commit pasó con `[OK] No errors`.
  - Pint del pre-commit no cambió ningún archivo (el índice solo difería del merge automático en `CHANGELOG.md`).
- **M2**: no hecho. Ver `bloqueo.md` (guarda 1b contra origin/develop sale ≠ 0).
