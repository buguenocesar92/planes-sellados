# seguridad-graneros — seg-ci-filtros (CI rápido, punto 1)

**Estado (4-dic):** PR #413 a develop abierto y en verde. Aprobado por Gemini y confirmado por Opus. **No está fusionado**:
espera a que el release #407 esté en main y desplegado (orden del coordinador).

## Qué cambia
- `tools/ci/cambios-por-ruta.sh` + job «¿Qué cambió en este PR?»: en un PR a develop, Pest, Playwright, Vision y
  Transcriptor corren solo si cambió lo suyo. Fallo abierto (base inválida, diff vacío o error → todo corre);
  cambios en `ci.yml` o `tools/ci/` → todo corre. Push a develop/main y PR a otras bases: todo, siempre.
- `tools/ci/ci-listo.sh` + job «CI listo»: un solo check que resume `ci.yml`, con lista blanca de saltos.
- Test `tests/Unit/FiltrosPorRutaDelCiTest.php` (casos de borde, candado de deriva, estructura exacta del YAML).
- Commits: 5d2ace91, 4a5c7ebc, f4714ee5 en `ci/rapido-develop`.

## Medición
- Antes: PR típico ~31 min (Playwright 27, Pest 14–18 por fragmento, emulador 13,5 tras Pest).
- Después: un PR que solo toca CI/tests/Android se ahorra Playwright (~27 min); uno que solo toca Vision o
  Transcriptor se ahorra Pest y Playwright. Un PR que toca la app no cambia: para eso son los puntos 2 y 3.

## Proceso
- Plan `seg-ci-filtros`: 15 rondas de crítica de Opus. Error del plan (node --test con dependencias ausentes) →
  `seg-ci-filtros-r2`: 9 rondas más.
- Constructores: Codex (rondas 1–2), sonnet en la ronda 3 (Codex sin cuota hasta las 5:48).
- Revisión: Gemini (3 rondas: CAMBIOS, CAMBIOS, aprobado provisional), confirmó Opus.
- Incidencia: la revisión 2 corrió sin `ARQ_REPLAN_AUTO=0` y Gemini reescribió el plan sellado; se restauró
  `plan-v1.md` (el reescrito quedó en `plan-v2-replan-descartado.md`).
- Emulador inestable una vez (`rastro-pantalla-apagada.spec.ts`, Doze); pasó al relanzar.

## Pendiente
- Prueba del salto en un PR real, después del merge: PR borrador a develop que solo toque `vision/app/caras.py`;
  `GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks <N> -R Graneros-Municipalidad/seguridad-graneros`
  debe dar Pest, Playwright, Transcriptor y emulador en skipping y «CI listo» en pass.
- Riesgos aceptados: sin `composer/npm/pip audit` en PR filtrados (los corre el push a develop); «CI listo» no
  cubre `secretos.yml`.
- Puntos siguientes del carril: medir Pest (`--profile`), tests impactados en PR, cachés, y la versión portable para
  hefesto-scaffold.
