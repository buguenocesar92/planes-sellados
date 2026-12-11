# portafolio-backend: integracion-fase1 — aprobado (30-nov-2026)

**Estado:** aprobado (revisión 2, Fable). Rama `feature/integracion-fase1` (último `2c22f04`), **solo en local** y
sin integrar a `develop`: la pantalla de casos espera a César.

## Qué quedó

- Une `feature/perimetro-totp` (`bb2019b`) y `feature/contenido-exportador` (`376ddba`) en `d9245f5`.
- `.env.example` conserva los dos bloques (`BIND_HOST` y `CONTENIDO_*`).
- Las pruebas del panel de casos entran con TOTP configurado; `CasosConTotpTest` cubre además que sin TOTP la lista
  de casos redirige a configurarlo.

## Evidencia (corrida por el arquitecto sobre `2c22f04`)

- Suite completa: 915 pasan, 26 omitidos, 1 riesgoso, ninguno falla. PHPStan nivel 8 sin errores. Pint sin diferencias.
- Escáneres estáticos con `--base develop`: 0 altos, 0 medios.
- E2E propio (antes de la unión, sobre el exportador): instantánea firmada → sitio construye con
  `CONTENIDO_EXIGIR=true`; un byte alterado aborta el build.

## Quién hizo qué

- Construyó Claude (sonnet): MiniMax sin saldo. Revisó Claude (Fable): Codex y Copilot sin cuota.
- Plan sellado sin crítica externa (DeepSeek sin saldo).

## Desvíos

- Una sola edición a pruebas existentes: `usuarioDeContenidoCon()` envuelve al usuario con `conAppDeAutenticacion()`.
  Ninguna aserción cambió.
- La Tarea final la registró el arquitecto.

## Pendiente

- **Subida bloqueada** (decisión de César): `strix-guard` marca dos valores de ejemplo heredados del scaffold y el
  pre-push impide empujar `main` directo. El remoto `buguenocesar92/portafolio-backend` sigue vacío.
- **Sin probar en navegador:** alta de TOTP, ingreso y pantalla de casos.
- Observaciones del revisor: tabla `casos` sin vigilancia en `EsquemaDiagramaTest`; instante con permisos por omisión
  al crear la clave privada (`ContenidoGenerarClave.php:36-42`); `IngresoConTotpTest.php:126` no comprueba el código
  de salida; una prueba «riesgosa» sin identificar.
