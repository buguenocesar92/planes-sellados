# Despliegue del hotfix del formulario público (venta-puestos) — 7-nov-2026

Autorización: César, 7-nov (merge a `main` con `AUTORIZAR_MAIN=1` + deploy a producción). Runbook §6.2.

## Pre-merge
- PR #23 `hotfix/claude-formulario-forasteros-20261106` → `main`, head `f60f50fdb7d302f6b6d3538243151c330d86f8b5`, MERGEABLE.
- `main` antes del merge: `b97336bc482725605d41bcfed40513f7b3a43841`.
- Diff (`gh pr diff 23 --name-only`): **no** toca `app/firestore.rules` ni `app/firestore.indexes.json`.
  Toca `.github/workflows/ci-cd.yml` y `app/firebase.test.json` solo para mover el puerto del emulador de CI 8380 → 8385
  (comentarios + fallback del paso "Confirmar que el emulador levanta"); no cambia el job `deploy`.
- `DEPLOY_FIREBASE=true` (variable del repo, 2026-10-26).
- Línea base Hosting (para rollback): release `sites/ferias-graneros/channels/live/releases/1793897449346000`,
  versión **`sites/ferias-graneros/versions/11d8929a5acbb3e1`**, 2026-11-05T16:50:49Z
  (etag index `5adf4916…`).
- Checks de la PR: run 42354185696 (pull_request).
- Run 42354185696: Aislamiento ✓, Tests ✓ (17m05s; reglas lentas por carga del host), Build ✓, Deploy skipped (PR). Sin relanzamientos.

## Merge
- `AUTORIZAR_MAIN=1 gh pr merge 23 --merge --match-head-commit f60f50fd…` → **MERGED** 2026-11-07T08:26:59Z,
  merge commit **`1131cea348123ee91cbd856ff40315b4af180b69`** (padres `b97336bc4827`, `f60f50fdb7d3`).
  No hizo falta `ARQ_PERMITIR_PROVISIONAL`.

## Deploy
- Push a main dispara run 42355535038 (CI sin deploy).
- `gh workflow run ci-cd.yml --ref main` → run **42355551203** (único dispatch; queda en cola tras el de push por concurrencia).
- Run 42355551203 (workflow_dispatch, sha `1131cea3`): Aislamiento ✓, Tests ✓, Build ✓, **Desplegar en Firebase ✓** — 09:04 UTC.
- Hosting nuevo: release `…/releases/1794042232524000`, versión **`sites/ferias-graneros/versions/921968c7b5e8a3d9`**,
  2026-11-07T09:03:52Z.
- `firestore.rules` publicado: sha256 `4810bc22…801b`, **idéntico** al de `main` previo (`b97336bc`): las reglas no cambiaron.

## Verificación en producción (Playwright headless, sin enviar el formulario; POST a la API y escrituras de Firestore bloqueados)
| Chequeo | Escritorio 1366×900 | Móvil 390×844 |
|---|---|---|
| Título «Inscripción: Formulario temporal» | ✓ | ✓ |
| Pregunta «¿es de la comuna?» ausente | ✓ | ✓ |
| Combobox de comuna con autocompletado (`role=combobox`) | ✓ | ✓ |
| Escribir «Graneros» + elegirla (↓ + Enter) → «La inscripción es solo para personas que no viven en Graneros.» (inline y en el resumen de errores) | ✓ | ✓ |

- Panel `https://ferias.municipalidadgraneros.cl/`: pantalla de login (Correo, Contraseña, Iniciar Sesión), **0 errores de consola**.
- Consola del formulario: `exchangeRecaptchaEnterpriseToken` → 403 «App attestation failed» y `requestStorageAccess` del iframe
  de reCAPTCHA. Es reCAPTCHA Enterprise puntuando bajo a Chromium headless; `app/src/lib/firebase.js` no cambió en este
  hotfix y la página igual leyó la configuración del formulario. No verificado con un navegador real: César debería abrir
  la URL y mirar DevTools (App Check 200) antes del lunes 9-nov.
- Observación menor (móvil): con «Graneros» escrito, el `<p id="comunaOrigen-error">` (z-20) queda encima de la opción
  «Graneros» del listbox e intercepta el clic; se elige con teclado. Intencional según `FormularioInscripcion.jsx:82`;
  no afecta a otras comunas (el aviso solo sale con Graneros).
- No se envió ninguna inscripción (la prueba de envío del runbook §6.2 queda para César, con datos de prueba).

Capturas: `capturas-produccion/formulario-escritorio.png`, `formulario-movil.png`, `panel-login-escritorio.png`.

## Rollback (no usado)
Hosting: Console → Hosting → release anterior (versión `11d8929a5acbb3e1`), o
`firebase hosting:clone ferias-graneros:11d8929a5acbb3e1 ferias-graneros:live`. Reglas: no cambiaron.

**Estado: DESPLEGADO Y VERIFICADO.**
