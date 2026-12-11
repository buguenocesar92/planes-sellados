# Pendiente ordenia-docker-coolify-supabase — cerrado 2026-12-09

Repo: `~/Dev/personal/ordenia-docker-coolify-supabase` · rama
`plan/ordenia-docker-coolify-supabase-w4-2026-10-20` (sin cambiar)
Estado final: working tree limpio, 3 commits locales, **nada publicado** (sin push, PR ni merge).

## Diagnóstico previo: el checkout era una réplica obsoleta, no trabajo a medias

Los 42 ficheros sucios eran **la misma entrega de endurecimiento** que ya está publicada en
`origin/develop`/`origin/main`, pero en la versión de octubre, anterior a las correcciones
posteriores. Contraste fichero a fichero contra `origin/develop`:

- `package.json`: `next 16.3.4` (CVE abierto) contra `16.4.6` en develop.
- `proxy.ts`: sin acotar el `x-request-id` (el cliente escribe en los logs) contra la
  versión acotada de develop.
- `lib/limits.ts`: 3 limiters contra 7 (faltaban los de vault/connections/entries y el
  freno de login por IP y por correo).
- `scripts/restaurar.sh`: sin auditar (filtraba credenciales) contra la versión auditada.
- `.github/workflows/ci.yml`: con el YAML que GitHub rechazaba.

Es decir: commitear esa réplica habría reintroducido vulnerabilidades ya corregidas. Se
sincronizó el checkout con el estado ya revisado en `origin/develop` (commit `269f0f4`) y
encima se terminó el trabajo que sí era único.

## Bloques de trabajo y qué se completó

1. **Sincronización con el estado endurecido ya publicado** — 67 ficheros: cabeceras de
   seguridad y CSP con nonce, log JSON por petición, `readJson`, mensajes de autenticación
   genéricos, límites por IP y por usuario, RLS efectiva (`002_ordenia_rls.sql` + `withUser`),
   ciclo de respaldo y restauración con auditoría redactada, CI (lint/typecheck/test/build/
   gitleaks), `docs/ROL-DE-APLICACION.md`, `docs/CONTRATO-RESPALDO.md`,
   `docs/DESPLIEGUE-COOLIFY-SUPABASE.md`, límites por uso, diálogos `<dialog>` con
   `showModal()`, textos sin el nombre del proveedor y `next` a 16.4.6 por los avisos de
   seguridad.
2. **Pruebas que se omitían en rojo por falta de entorno** — el workflow ya decía "el build
   va antes que los tests… sin build se omiten con motivo", pero el código no lo cumplía:
   las tres pruebas de arranque (`headers-standalone`, `json-invalido`, `rate-limit-standalone`)
   fallaban sin `.next/standalone/server.js` y `rls-real.test.mjs` rompía entero con
   `ERR_MODULE_NOT_FOUND` al importar `pg` a nivel de módulo, aunque su test ya estaba
   marcado para omitirse. Ahora se omiten con motivo explícito y el módulo `pg` se importa
   dentro.
3. **Divergencia con el gemelo `ordenia`** — `docs/DIVERGENCIA.md` (tabla medida contra el
   gemelo en su rama archivada `archivo/ordenia-w4-20261020`, commit `02cbbe7`: qué está
   portado, qué sigue pendiente y qué quedo más adelante aquí y hay que portar al gemelo) y
   `tests/divergencia.test.mjs` (5 tests que comprueban que lo declarado existe).

## Commits (locales, sin publicar)

| hash | mensaje |
|---|---|
| `7c3f5ab` | chore(sync): alinea la variante de distribucion con el estado endurecido ya publicado |
| `ca335c6` | fix(tests): omitir con motivo las pruebas que necesitan build o el modulo pg |
| `8f8bf53` | docs: documenta la divergencia con el gemelo ordenia y la fija con un test |

## Evidencia

- `node --test tests/*.test.mjs` → **103 tests: 91 pasan, 0 fallan, 12 omitidos con motivo**
  (antes: 96 tests con **4 fallos**).
- `bats tests/backup_restore.bats` → **16/16 en verde**.
- `shellcheck -S warning scripts/respaldo.sh scripts/restaurar.sh` → sin avisos.
- `gitleaks detect --source . --no-banner --redact` → **no leaks found** (35 commits).
- `node --test tests/divergencia.test.mjs` → 5/5.

## Fuera de alcance / pendientes

- `npm run typecheck` y `npm run build` **no se ejecutaron**: este checkout no tiene
  `node_modules` y la instalación de paquetes no está autorizada en esta fase (el propio
  `docs/DIVERGENCIA.md` lo deja anotado). Por eso las pruebas de arranque quedan omitidas
  con motivo y no se han podido ejercitar en vivo.
- La devDep `eslint` sigue sin declararse: el paso de lint de la CI continúa siendo aviso.
- Siguen pendientes `axe-core`/`jsdom` (a11y real) y `@playwright/test` (E2E), y la
  **decisión operativa de activar el rol de aplicación** en la base (`docs/ROL-DE-APLICACION.md`).
- La rama `plan/…` queda con el mismo contenido que `develop` más la divergencia: al
  integrarla, el resultado es añadir `docs/DIVERGENCIA.md` y su test. No se integró nada.
- Push, PR, merge, release: **no** (fuera del encargo).
