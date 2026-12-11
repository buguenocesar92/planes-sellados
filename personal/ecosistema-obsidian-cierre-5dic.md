# ecosistema-obsidian — cierre (5-dic-2026)

```
Repo: ecosistema-obsidian (buguenocesar92/ecosistema-obsidian, privado)
Estado inicial: rama local `bugfix/strix-ecosistema-obsidian-2026-10-20`, sin upstream y sin
  publicar. La rama NO tenía trabajo: cero commits por delante de `main` (5142ea4) y el working
  tree limpio. El reflog muestra que se creó el 20-oct-2026 03:23 (como `security/strix-...`),
  se renombró a `bugfix/strix-...` a las 03:55 y nunca se commiteó nada. El remoto tampoco
  aceptaba el push: el repo está ARCHIVADO (de solo lectura) desde antes de esa rama.
Qué hice: verifiqué qué cambiaba la rama (nada), implementé con TDD los arreglos de seguridad
  documentados para este repo en la auditoría del 1-dic, los dejé commiteados en la rama local
  `bugfix/strix-ecosistema-obsidian-2026-10-20` (2 commits) y NO los publiqué: el remoto es de
  solo lectura y el repo está archivado a propósito.
PR: (no hubo: el repo no acepta pushes)   Merge develop: (no hubo)   Release main: (no hubo)
CI: no se pudo correr. Al hacer `git push` el remoto responde literal:
    "ERROR: This repository was archived so it is read-only. fatal: No se pudo leer del repositorio remoto."
  Tampoco se pudo crear la rama `develop` en el remoto (el repo no tiene ninguna y tampoco
  acepta pushes). La CI local quedó en verde: `pytest -q` -> 45 passed (antes 42).
Producción: no despliega. La unidad systemd (`ecosistema-obsidian.timer`) está DESACTIVADA e
  INACTIVA en esta máquina, y el repo escribe en `~/Dev/obsidian-vault-ecosistema/Generado/`,
  no en la bóveda real `~/ObsidianVaultEcosistema`. La bóveda real la escribe `scaffold
  obsidian:sync` (hefesto-scaffold). Este repo no toca `~/ObsidianVaultEcosistema` ni su bloque
  `HEFESTO:AUTO`: no se editó nada de la bóveda.
Qué quedó a medias:
  - PUBLICAR: los 2 commits quedan solo en el disco (rama local
    `bugfix/strix-ecosistema-obsidian-2026-10-20`, worktree
    `/home/cesar/ai-worktrees/obsidian-strix`). Causa: el repo está archivado, que es de solo
    lectura. No lo desarchivé porque el archivado es deliberado (ver abajo).
  - El arreglo queda sin equivalente pendiente: se verificó que la implementación viva
    (`scaffold obsidian:sync`) ya tiene controles equivalentes o más fuertes
    (`EscritorDeBoveda::comprobarCarpetas()` exige que las carpetas estén dentro de la bóveda
    y no sean symlinks, y la escritura compara `realpath(dirname($temporal))` con el destino;
    `Clasificador` tiene veto fijo a muni-kit/Codelco). No hay nada que portar.
```

## Por qué el repo está archivado (y por qué no lo desarchivé)

- El plan del 1-dic (`~/Dev/reports/personal/hefesto-plan-open-source-20261201.md`) lista
  `ecosistema-obsidian` como **"Superseded por `obsidian:sync`"** con la acción **"Archivar"**
  (además: 159 menciones municipales, que publicarlo revelaría información de otra entidad).
- La migración del 27-nov (`hefesto-scaffold-obsidian-sync.md`) desactivó
  `ecosistema-obsidian.timer` y movió `Generado/` a `~/Dev/_archivo-20261127/`.
- La auditoría del 1-dic (EO-1) dice: "si ya la reemplazó `obsidian:sync`, desactivar el timer
  y archivar el repo". Las dos cosas ya están hechas.
- El remoto lo confirma: `isArchived: true`, último push el 2026-10-11.

Desarchivar para empujar dos commits contradiría una decisión escrita. El repo queda como está.

## La rama `bugfix/strix-...` no tenía nada: qué se hizo en su lugar

El nombre de la rama decía "arreglo del escáner de secretos (strix)". Se verificó:

- `gitleaks detect` sobre el repo (historial completo): **"no leaks found"**. No había ningún
  secreto que arreglar.
- `git log develop..bugfix/strix-ecosistema-obsidian-2026-10-20`: vacío. `git diff` contra
  `main`: vacío. Working tree limpio.

Lo que sí había eran los hallazgos de la auditoría del 1-dic para este repo, sin cerrar. Se
implementaron con TDD (rojo → mínimo → verde), cada uno con su test:

1. **El nombre del proyecto se usaba como nombre de archivo dentro de `<vault>/Generado/`.**
   Con un separador de ruta (`../fuera`) la nota se escribía FUERA de esa carpeta, en el vault
   y en cualquier lado de arriba. Ahora `nombre_de_archivo_seguro()` valida el nombre antes de
   usarlo y, por si se colara, `write_vault()` comprueba que el archivo resuelto quede dentro
   de la carpeta de la entidad; `run()` lo omite y lo registra como `OMITIDO` con el motivo.
   *Verificado que los tests lo detectan:* revirtiendo cada capa por separado, el test
   `test_nombre_con_puntos_no_escapa` falla (el archivo se escapa a `vault/fuera.md`) y
   `test_run_omite_y_registra_un_nombre_que_se_sale_del_vault` falla (el log dice
   `OK ../fuera` en vez de `OMITIDO ../fuera`).
2. **Las entidades no se mezclan.** MuniKit (Codelco) no tiene carpeta y sus repos no entran;
   el nombre retirado "KraftDo" pasa a "Hefesto" (tag `hefesto`). El prefijo de paquete
   `kraftdo/` se mantiene en `INTERNAL_DEP_PREFIXES` porque hay paquetes publicados con ese
   vendor (`kraftdo/hefesto-portal`, `kraftdo/recordatorios`): se acepta `hefesto/` para los
   nuevos y el viejo para los que ya existen.
3. **Las acciones del CI fijadas por SHA** (`actions/checkout@3d3c42e`, `actions/setup-python@ece7cb0`)
   y el runner explícito (`ubuntu-24.04` en vez de `ubuntu-latest`).

Commits (rama local `bugfix/strix-ecosistema-obsidian-2026-10-20`, base `origin/main` = 5142ea4):

- `150fc19 fix(seguridad): el nombre no puede sacar la nota del vault y las entidades no se mezclan`
- `f676235 ci: fijar las acciones por SHA y el runner por version`

Verificación local: `pytest -q` -> **45 passed** (42 antes), sin red y sobre fixtures propias.

## Si César quiere publicarlo

Dos caminos, en orden de preferencia:

1. **No publicarlo** (lo recomendado): la implementación viva ya cubre los dos puntos de
   seguridad, el repo está archivado a propósito y sus notas old-fashioned no interestan.
2. Si aun así se quiere dejar el arreglo en el repo: `gh repo unarchive buguenocesar92/ecosistema-obsidian`,
   empujar la rama, crear `develop` desde `main` (el gate local exige `HUMAN_OVERRIDE=1` para
   esa rama) y abrir el PR. Con el repo archivado el push falla con
   "This repository was archived so it is read-only".
