# hefesto-probanza — cierre 6-dic-2026

Repo: Hefesto-spa/hefesto-probanza (privado)
Estado inicial: `main` = `develop` = `f23a341` («Importa el código desde hefesto-probanza.zip»). PR **#1** «Anonimiza el árbol: sin nombre ni dominio del cliente auditado» (`bugfix/claude-auditoria-anonimizar`, 3 commits) abierto desde el 2-dic **contra `main`**. **El repo no tiene CI** (no existe `.github/workflows`). No hay clon en `~/Dev/personal`.
Es producto real: Node ≥ 20 sin dependencias (`nucleo/`, `server/`, `cli/`, `puerta/`, `mesa/`, `panel/`), el «eje de evidencia» que cruza los consentimientos de ARCOP con las salidas del anonimizador.
Qué hice: cambié la base del #1 a `develop` (el flujo no admite PR directos a `main`; como `develop` = `main`, el diff no cambia). Verifiqué en local y dejé la evidencia en un comentario del PR. **No lo mergeé**, porque el repo no tiene CI (regla 8 del protocolo).
PR: #1 https://github.com/Hefesto-spa/hefesto-probanza/pull/1 (abierto, base `develop`, `MERGEABLE`)   Merge develop: —   Release main: —
CI: **no existe.** Local (Node 22.23.4, `npm test` = `node tools/probar.mjs`):
- base `f23a341`: 152 tests, 98 pasan, **53 fallan**, 1 saltado.
- PR `154a6a7`: 156 tests, 102 pasan, **53 fallan**, 1 saltado. Son los mismos 53 por nombre; uno solo cambia de texto por la anonimización («el del colegio» → «el de la organización auditada»).
- Los 53 son `ENOENT` sobre fixtures que el `.gitignore` excluye a propósito (`mesa/fixtures/spaudit-informe-real.json`, `puerta/fixtures/vulnerabilidades-strix.json`, `config/entidad.ejemplo.json` y otros): la suite no puede quedar en verde desde un clon limpio, ni antes ni después del PR.
- `node --test tests/anonimato.test.mjs`: 4 de 4.
Producción: no despliega (no hay workflow ni receta).
Qué quedó a medias:
- **#1 abierto por falta de CI.** Para cerrarlo: (1) un workflow mínimo con `npm test` en Node 22; (2) que la suite no dependa de fixtures ignorados (versión sintética versionada o `skip` explícito cuando faltan), o la CI quedará roja con los 53 `ENOENT` de base.
- `config/entidad.ejemplo.json` está en el `.gitignore` aunque su nombre dice «ejemplo» y 6 tests lo necesitan: conviene versionar un ejemplo sintético.
- Pendiente menor que el propio PR declara: `README.md:535` llama «corrida real» al informe del fixture que `README.md:469` declara inventado.
- `feature/publicacion-cambios-locales-20261026` (remoto): un commit «chore: publica cambios locales pendientes» sin trabajo identificable. No se integró.
- La historia de git no se reescribió (el nombre del cliente sigue en los commits viejos): el repo es privado y el PR lo deja así a propósito.
