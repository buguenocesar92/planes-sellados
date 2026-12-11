# CERRADO — ci-repos-sin-cas (y vivo-con-main)

- Fecha: 2026-12-10 (carril c07, arquitecto Opus).
- Motivo: obsoleto por decisión de César del 2-dic-2026 02:30 («el código de graneros y de hefesto no pasa nunca más
  por el Xeon»; CI y CD en GitHub Actions). La memoria `ci-xeon-apagado-20261202` lista explícitamente como obsoletos
  «el plan ci-repos-sin-cas y la integración vivo-con-main (sin push)».
- Estado del trabajo: `vivo-con-main` con revisión 1 APROBADO (1-dic 21:37); `ci-repos-sin-cas` construido (81c2d7e,
  fab40b6) con la verificación final cortada (bloque `final` abierto, sin revisión). No se publica: el despachador
  municipal ya no corre en el Xeon y la rama viva no se integra a `main`.
- Qué lo cubre: el CI de los repos municipales en GitHub Actions (RUNNER_CI=github). La rama
  `feature/vivo-con-main-20261201` queda local, sin push, sin borrar.
