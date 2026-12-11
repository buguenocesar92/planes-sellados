# hefesto-vps-administrado-coolify — Integración (5-dic-2026)

Repo: `Hefesto-spa/hefesto-vps-administrado-coolify`
Entidad: Hefesto (personal). Token: `buguenocesar92`. Push por SSH a la organización.

Estado inicial: rama `feature/integracion-receta-respaldo` creada sobre `0cc09bc` (`main`/`develop` de la
organización, sin `develop` en el remoto). Sin CI en el repo. Sin receta de despliegue, sin contrato de
respaldo ejecutado, sin entrada de catálogo.

Qué hice: escribí la receta única en `deploy/`, el contrato de respaldo `backup.py` / `restore.py` /
`check_backup.py` con su prueba real, la CI de la organización y el `catalogo.yaml`. Publicación completa:
PR a `develop` → CI verde → merge `--merge` → release a `main` con `AUTORIZAR_MAIN=1`.

PR: https://github.com/Hefesto-spa/hefesto-vps-administrado-coolify/pull/1 (develop)
Release: https://github.com/Hefesto-spa/hefesto-vps-administrado-coolify/pull/2 (main)
Merge develop: `ab85b1710c65f7935ebfd74913ebd6e5b487bf8b`
Release main: `ecc58a30e1458a6724a2db49ac05f3d632a44817`
Commits propios: `ef224b9` (receta + contrato + CI), `9fb6d6b` (fix de la carrera al sembrar la base de prueba)

## Los cinco puntos

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta de despliegue única | **done** | `deploy/compose.yaml`, `deploy/.env.example` (solo nombres), `deploy/README.md` con el orden de instalación. `docker compose config` con la plantilla renderizada: exit 0 |
| 2. Contrato de respaldo y restauración | **done** | Probado de verdad contra un PostgreSQL efímero con datos sintéticos: `backup.py` genera el respaldo, `check_backup.py` lo acepta, la base se vacía y `restore.py` la repuebla con la fila recuperada. `restore.py` además se niega a sobrescribir un destino ocupado. Vive en `tests/contrato_respaldo.bats` y corre en la CI |
| 3. Secrets | **done** | `.env.example` y `deploy/.env.example` con nombres de variable, nunca valores. `gitleaks detect` (8.18.4, la versión que fija la CI) limpio sobre el historial |
| 4. Catálogo | **done** | `catalogo.yaml` en la raíz del kit, con estado, URL y recipe. El catálogo del portal de herramientas **no se tocó**: vive en otro repo y otro carril |
| 5. Despliegue | **no desplegado** | Verificado contra la API de Coolify. Detalle abajo |

## Criterio de cobertura del respaldo

Cubre la base interna de Coolify (`pg_dump` en formato custom desde el contenedor `coolify-db`) y todo el
árbol de datos de la instancia, incluidos `source/.env` y `ssh/keys/`. **No** cubre los volúmenes Docker ni
las bases de las aplicaciones que el panel despliega: eso es responsabilidad de cada aplicación.
Frecuencia documentada: diaria a las 03:17 mediante `config/coolify-backup.timer`.

## CI

- Job `Compose, sintaxis, pruebas y secretos`: **success** (commit `9fb6d6b`).
- Job `Analisis de vulnerabilidades y secretos`: **success**.
- Pasos verificados en verde: render del compose, `py_compile`, `shellcheck`, `bash -n`, suite `bats` (3
  pruebas) y `gitleaks`.

La primera corrida de CI falló: el entrypoint de PostgreSQL levanta el servidor antes de crear la base, así
que `pg_isready` respondía mientras la base `coolify` todavía no existía. Se corrigió esperando la consulta
real con reintentos (`9fb6d6b`) y volvió a verde.

## Producción

**No hay despliegue en Coolify, y no se afirma lo contrario.** El kit es el que instala el panel Coolify en un
VPS, así que su "producción" es una instalación del panel en un servidor de destino. Verificado:

- API de Coolify `http://10.77.0.1:8000`, versión 4.4.6, responde `200` en `/api/health` con `OK`.
- Recursos totales en el panel: **1** (el servicio `supabase`, `running:healthy`). Aplicaciones: 0. Bases de
  datos: 0. Ningún recurso de este kit.
- En este equipo no existe `/data/coolify` ni `/data/backups`, y no hay contenedores `coolify*`.

Acción manual pendiente: el kit se despliega instalando el panel en un VPS limpio
(`scripts/instalar-coolify.sh --instalar`), no hay flujo de despliegue automático desde GitHub.

## Qué quedó a medias

1. **Instancia real de Coolify.** El contrato de respaldo se probó contra un PostgreSQL efímero con el mismo
   nombre de contenedor que espera el script, no contra una instancia de Coolify instalada. Instalar, respaldar
   y restaurar una instancia real sigue pendiente, con 33 pruebas concretas listadas en
   `docs/07-PRUEBAS-DE-ACEPTACION.md` (sección 2).
2. **`develop` no existía en la organización.** Se creó apuntando al mismo commit ya publicado de `main`
   (`0cc09bc`) para poder abrir el PR. El push directo a `develop` está bloqueado por el hook local
   `pre-push.xeon-strix-original`, por diseño: esas ramas solo cambian vía PR.
3. **Los scripts no son idempotentes con el `APP_KEY` de otra instancia.** Es el comportamiento correcto
   (upstream advierte que las credenciales cifradas no se descifran con otra clave), pero significa que
   restaurar sobre un destino con otra `APP_KEY` exige `--force` explícito.
