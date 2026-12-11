# portafolio-backend: endurecimiento-fase1 — aprobado (30-nov-2026)

**Estado:** aprobado (revisión 4, Fable). Rama `feature/endurecimiento-fase1` (3 commits sobre `2c22f04`, último
`47088dd`), **solo en local** y sin integrar a `develop`.

## Qué quedó

- La prueba de esquema vigila la tabla `casos` y su `slug` único.
- `contenido:generar-clave` crea carpeta y archivo con máscara `0077` y la restaura al salir.
- La prueba del rescate comprueba que `panel:codigo-de-rescate` termina con código 0.

## Evidencia (corrida por el arquitecto sobre `47088dd`)

- Suite completa: 918 pasan, 26 omitidos, 1 riesgoso, ninguno falla. PHPStan nivel 8 sin errores. Pint sin diferencias.
- Escáneres estáticos con `--base develop`: sin hallazgos altos.

## Quién hizo qué

- Construyó Claude (sonnet); revisó Claude (Fable). Plan sellado sin crítica externa (DeepSeek sin saldo).
- La ronda 1 no construyó nada: la instrucción que le pasó el arquitecto al constructor pedía solo verificar. Error del
  arquitecto, corregido en la ronda 2.

## Pendiente (observaciones del revisor, las tres vienen del plan)

- Ninguna prueba detecta que se quite el `umask(0077)`; lo cubre solo un `grep`. Los retornos de error que pasan por el
  `finally` no tienen prueba propia, y la prueba «restaura la máscara cuando la clave ya existe» pasa de forma trivial.
- Las pruebas nuevas dejan carpetas `claves-*` en el directorio temporal del contenedor.
- La prueba «riesgosa» es `tests/Feature/MfaCodeNotificationSeEnviaTest.php:27`, heredada del scaffold: sin archivo de
  registro no comprueba nada. Se corrige en `hefesto-scaffold`.
- Subida bloqueada y pantallas sin ver en navegador: igual que en `portafolio-backend-integracion-fase1.md`.
