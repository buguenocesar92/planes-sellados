# Pendiente: calify-fit — 2026-12-09

**Repo:** `~/Dev/personal/calify-fit` · **Rama:** `main` (sin cambios; 66 commits detrás de `origin/main`)

## Qué estaba a medias

Dos ficheros sin commitear, y uno de ellos era una prueba **sin implementación**:

- `tests/day-rollover.test.ts`: la prueba del reinicio del panel al cambiar de día, importando
  `rolloverDashboard` de `../src/lib/day` — **ese módulo no existía**. La prueba no podía pasar.
  El archivo es byte a byte el mismo que el de la rama `feature/claude-cierre-20261209` (commit
  `3c462f3`, «feat(dia): el panel reinicia al cambiar de día…»), que sí tiene la implementación.
- `docs/superpowers/specs/2026-11-11-calify-cierre-design.md`: el diseño del cierre a producción,
  del que cuelgan los planes por etapa (`cifrado-local`, `funciones-pwa`, `pasos-e2e`,
  `backend-api`, `modo-live`, `album-drive`). Nadie lo tenía versionado: **todos esos planes
  apuntaban a un documento que no estaba en el repositorio**.

El bug de fondo: la PWA puede quedar abierta cruzando la medianoche y los pasos y los minutos del
día anterior seguían en «Hoy»; las vistas que filtran «hoy» miraban la fecha equivocada.

## Qué completé

- `src/lib/day.ts` (nuevo): `rolloverDashboard` y `panelDelDia` como **funciones puras**. El mismo
  texto de día devuelve el MISMO objeto (referencia) para no repintar de más; si el día cambió, el
  panel pasa al día nuevo con la actividad de ese día (o en cero si todavía no hay nada).
- `src/context/AppContext.tsx`: el contexto revisa el día **cada minuto** y **al volver a la
  pestaña** (`visibilitychange`), lee la actividad del día nuevo del almacén cifrado
  (`activity:<fecha>`) y aplica el cambio. La lectura va con `try/catch`: si el espacio cifrado se
  bloquea en medio del vuelo, el panel queda como estaba y no sale una promesa rechazada.
- `tests/rollover-panel.test.ts` (nuevo): el panel lee el almacén **sólo** cuando el día cambió,
  aplica lo que hay del día nuevo y conserva los campos que no son de actividad.
- Versioné la especificación del cierre.

## Evidencia

- `vitest run` (suite completa) → **112 passed, 18 ficheros**, 0 fallos.
- Los 2 ficheros de prueba del cambio → 7 tests en verde.
- `tsc --noEmit` → exit 0.
- `astro check` → **0 errores, 0 avisos** (el único aviso es preexistente, en
  `tests/secure-store.test.ts`).
- `npm run build` (Astro + precaché) → **verde**, 25 recursos en el precaché.
- `node_modules` estaba vacío en el checkout: hubo que reinstalar (`npm ci`) para poder verificar.

## Commits

- `865fea3` — `feat(dia): el panel reinicia al cambiar de día`
- `99f7cae` — `docs(spec): versiona el diseño del cierre a producción`

## Qué quedó fuera

- **La otra mitad del commit upstream (`3c462f3`) no se trae**: la duración real de la pausa de
  calma al bloquear (el `elapsedPanic` y el guardado antes de limpiar la memoria). No era el
  trabajo pendiente de este checkout (no había ni prueba ni diff para eso) y el bug sigue
  observable en `main`: `lockNow` borra los eventos de pausa con `durationSeconds` en 0.
  Queda pendiente para cuando se retome la línea de la bóveda.
- No se tocó la rama `feature/claude-cierre-20261209`, que ya tiene esta feature y 335 commits
  por delante de `main`: `main` está **66 commits detrás** de `origin/main` y el trabajo aquí queda
  como cherry-pick pendiente, no como push.
- Sin push, PR, merge, release ni despliegue.
