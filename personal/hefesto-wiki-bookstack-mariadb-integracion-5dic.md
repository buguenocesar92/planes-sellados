# hefesto-wiki-bookstack-mariadb — Integración (5-dic-2026)

Repo: `Hefesto-spa/hefesto-wiki-bookstack-mariadb`
Entidad: Hefesto (personal). Token: `buguenocesar92`. Push por SSH a la organización.

Estado inicial: rama `feature/integracion-bookstack` creada sobre `f79e2e6`, que ya estaba en `develop` (PR #6,
mergeado). El kit tenía el compose en la raíz y el contrato de respaldo ya integrado, pero **no** tenía receta
de despliegue en `deploy/`, ni entrada de catálogo, y su `.env.example` traía valores de ejemplo.

Qué hice: escribí la receta única en `deploy/`, el `catalogo.yaml`, pasé el `.env.example` a nombres de
variable y corregí un defecto real en la CI. Publicación completa: PR a `develop` → CI verde → merge
`--merge` → release a `main` con `AUTORIZAR_MAIN=1`.

PR: https://github.com/Hefesto-spa/hefesto-wiki-bookstack-mariadb/pull/8 (develop)
Release: https://github.com/Hefesto-spa/hefesto-wiki-bookstack-mariadb/pull/9 (main)
Merge develop: `925db527858b38a1f8d5a5806ca7a141e60fa058`
Release main: `520f9560d1bcbaee57acb50f8677b6784feaa11e`
Commit propio: `ba85658` (receta + catálogo + fix de la CI)

## Los cinco puntos

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta de despliegue única | **done** | `deploy/compose.yaml`, `deploy/.env.example` (solo nombres), `deploy/README.md` con el orden de instalación en Coolify. `docker compose config` limpio tanto con la raíz como con `deploy/` |
| 2. Contrato de respaldo y restauración | **done** | Ya venía integrado y probado en la rama base (PR #6): `backup.py` → `check_backup.py` → base vacía → `restore.py` con las tablas recuperadas. Suite `bats` de 11 pruebas en verde. Criterio y frecuencia documentados en `docs/CONTRATO-RESPALDO.md` |
| 3. Secrets | **done** | `.env.example` raíz y `deploy/.env.example` con nombres de variable, nunca valores. `gitleaks detect` (8.18.4, la versión que fija la CI) limpio. El `.gitleaks.toml` versionado se conservó: es el allowlist de las plantillas de ejemplo |
| 4. Catálogo | **done** | `catalogo.yaml` en la raíz del kit, con estado, URL y recipe. El catálogo del portal de herramientas **no se tocó**: vive en otro repo y otro carril |
| 5. Despliegue | **no desplegado** | Verificado contra la API de Coolify. Detalle abajo |

## Corrección en la CI (defecto real, no cosmético)

La CI renderiza el compose sustituyendo por un marcador los valores vacíos del `.env.example`. El marcador era
`__PLACEHOLDER__`, que **no es un nombre de proyecto válido** en Compose: solo admite minúsculas, dígitos,
guion y guion bajo, y debe empezar por letra o dígito. Al pasar el `.env.example` a nombres de variable, el
render de la CI pasó a fallar con `invalid project name "__PLACEHOLDER__"`.

El marcador ahora se deriva del nombre de cada variable (`placeholder_render_<variable>`), que además evita que
los volúmenes `database` y `config` salgan con el mismo nombre. Verificado: `docker compose config` exit 0 con
la raíz y con `deploy/`.

## Criterio de cobertura del respaldo

Lo cubre `docs/CONTRATO-RESPALDO.md`, que es normativo y compartido con los demás kits del flujo orquestado:
el `.env` nunca se copia en claro (solo `env.vars`, y `env.age` si hay receptor `age`), el volumen de
configuración con el `APP_KEY` viaja cifrado o no viaja, `manifest.json` lleva siempre las cinco claves del
contrato, y toda restauración deja rastro de auditoría. Frecuencia y destino los define el extremo que
almacena (Kopia), no este kit.

## CI

- Job `Compose, sintaxis, pruebas y secretos`: **success**.
- Job `Analisis de vulnerabilidades y secretos`: **success**.
- Checks adicionales del repo: `CodeQL` **success**, `Analyze (python)` **success**.
- Pasos verificados en verde: render del compose, `py_compile`, `shellcheck`, `bash -n`, suite `bats` (11
  pruebas) y `gitleaks`.

## Producción

**No hay despliegue en Coolify, y no se afirma lo contrario.** Verificado:

- API de Coolify `http://10.77.0.1:8000`, versión 4.4.6, responde `200` en `/api/health` con `OK`.
- Recursos totales en el panel: **1** (el servicio `supabase`, `running:healthy`). Aplicaciones: 0. Bases de
  datos: 0. Ningún recurso de este kit.

Acción manual pendiente: crear en Coolify un recurso Docker Compose con `deploy/compose.yaml`, cargar las
variables como Secrets, y abrir el dominio por HTTPS contra `wiki:80` sin publicar `db`. El bootstrap privado y
la MFA inicial están en `docs/COOLIFY.md`.

## Qué quedó a medias

1. **Sin despliegue.** El kit está en estado `preparado-no-desplegado`: no hay instancia de BookStack en
   Coolify ni URL pública que reportar. `catalogo.yaml` lo declara así, con `url: null`.
2. **El Compose de `deploy/` duplica el de la raíz con mensajes distintos** (el de `deploy/` dice "cargar en el
   gestor de secretos"). Se mantiene a mano en vez de generarse, así que puede divergir. La CI renderiza el de la
   raíz; el de `deploy/` solo se verificó localmente.
3. **`restore.py` necesita receptor `age` para restaurar la configuración.** Sin la clave privada
   (`AGE_IDENTITY_FILE`), el `.env` y el volumen de configuración no se restauran: hay que regenerar el
   `APP_KEY` del destino. Es el diseño del contrato, no un fallo, pero condiciona el despliegue real.
4. **Dominio y SMTP sin configurar.** `SMTP_*` está vacío: los correos fallarán hasta activarlo.

---

## Segunda pasada (6-dic, tarde): huecos cerrados

La pasada anterior dejó tres huecos frente a los cinco puntos; se cerraron en el PR #10.

Repo: hefesto-wiki-bookstack-mariadb
Estado inicial: receta y catálogo ya en `main` (PR #8/#9), pero `catalogo.yaml` sin licencia ni contrato de respaldo, `deploy/compose.yaml` divergiendo a mano del de la raíz (el punto 2 de «Qué quedó a medias» de arriba), restauración sin medir por fila y `.gitleaks.toml` con `[allowlist]` y `[[allowlists]]` a la vez.
Qué hice: rama `feature/integracion-catalogo-5dic` desde `develop` (worktree `~/Dev/ai-worktrees/hefesto-wiki-bookstack-mariadb-integracion-5dic`), commit `63e8d75`; PR → CI verde → merge → release → CI verde → merge con `AUTORIZAR_MAIN=1`. `63e8d75` verificado como ancestro de `main`. Sin tags.
PR: #10 https://github.com/Hefesto-spa/hefesto-wiki-bookstack-mariadb/pull/10   Merge develop: `d960b7c682d5b6d729dc5fcac58c68a42cad3d87`   Release main: #11 `2ab2d436c58f3a628e1c11f22416b4db135aef91`
CI: PR y release en verde (compose, sintaxis, bats, gitleaks 8.18.4, trivy, CodeQL).
Producción: **no desplegado**. Coolify 4.4.6: proyecto `hefesto` con 0 aplicaciones; único recurso `supabase`.
Qué quedó a medias: alta manual en Coolify; SMTP sin configurar.

| Punto | Cambio |
|---|---|
| 1. Receta | `deploy/compose.yaml` pasa a ser **copia exacta** del de la raíz; `tests/receta.bats` lo comprueba junto con el `.env.example` de `deploy/` (sin valores y con todas las variables). |
| 2. Respaldo **probado** | `tests/ensayo-restauracion.sh`: MariaDB 11.4 + BookStack 26.09.1 en proyecto efímero; fila testigo + archivo en `config` → `backup.py` con receptor age → `check_backup.py` OK → `DROP TABLE`, base recreada vacía (`tablas_tras_destruccion=0`), `config` vaciado → `restore.py --confirmar` → **`restored_rows=1`**, `users antes=2 despues=2`, `archivo_testigo=testigo`, `wiki` *healthy*. |
| 3. Secrets | `.gitleaks.toml` solo con `[allowlist]`. gitleaks 8.18.4 (historial y árbol) y 8.30.1: sin hallazgos. |
| 4. Catálogo | Licencias: BookStack **MIT**, imagen LinuxServer **GPL-3.0**, MariaDB **GPL-2.0** (Ley 17.336); imágenes por digest, variables, contrato y resultado del ensayo. Se conservan las claves anteriores (`estado`, `url`, `recipe`, `compose`). |
| 5. Despliegue | Sin cambios: no desplegado. |

Suite local: `bats tests/` 15/15.
