# atencionvecino — av-ci-sin-xeon / av-ci-sin-xeon-r2 (rama `ci/sin-xeon`)

- 10-dic. Carril «el CI corre siempre en runners de GitHub»: los workflows `ci.yml`, `imagen.yml`,
  `limpieza-ghcr.yml` y `secretos.yml` dejan de elegir el runner propio (Xeon) y quedan en `ubuntu-latest`;
  el despliegue municipal (`imagen.yml:desplegar`, `runs-on: [self-hosted, municipal]`) queda intacto.
- Contrato: `tests/Unit/CiSinXeonTest.php` (PHPUnit, el runner del repo) comprueba que ningún workflow
  menciona `RUNNER_CI`/Xeon y que el único job con runner propio es `imagen.yml:desplegar`. El comprobador
  del arquitecto da `SIN_XEON_OK`.
- CI en rojo por avisos de dependencias (no del código de la rama): `composer audit --no-dev` fallaba con
  laravel/framework < 13.46 y nesbot/carbon <= 3.15.1 (avisos del 2-dic al 9-dic). Lo arregla `5e6a14a`,
  que develop ya traía (PR #209); la rama lo recibió con la fusión `6ea5d92`, publicada en
  `origin/ci/sin-xeon`. CI en esa punta: 4/4 checks verdes («Pint + PHPUnit» incluido).
- Revisión: Codex dio CAMBIOS 3 rondas (r2) y 2 (r1) objetando que esa segunda fusión de develop está fuera del
  plan sellado y pidiendo CI verde «sin depender de la actualización de dependencias» — imposible: sin el
  `composer.lock` actualizado el paso `composer audit` deja cualquier punta en rojo. Claude (opus).APROBADO
  ambas: el plan r2 ya había modificado formalmente el plan (el repo no tiene Pest) y el comentario de
  `imagen.yml` quedó en las dos líneas que el plan r2 fija.
- Sin push, PR ni merge desde este carril (no estaba autorizado). La PR sigue abierta para la confirmación de
  otra casa (zona sensible: `.github/workflows/`).
- Anotaciones del carril (contexto,no evidencia): `anexo-2026-12-10-estado-carril.md` en los dos directorios
  `.superpowers/minimax/` del worktree `/home/cesar/ai-worktrees/atencionvecino-ci-sin-xeon`.
- Observación sin bloqueo: un comando del escáner quedó registrado con el SHA de base mal escrito (un carácter
  de más); el comando del plan, con el SHA correcto, está en verde y es el que vale. No queda ninguna ref
  temporal en el repo (verificado con `show-ref`, `replace -l` y `tag -l`).
