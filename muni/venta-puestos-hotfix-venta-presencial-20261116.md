# venta-puestos: hotfix de la venta presencial en producción (2026-11-16)

Cerrado y desplegado. Verificado el 17-11-2026 contra GitHub. Producción es Firebase (hosting, funciones y reglas): no hay imagen de contenedor.

## Qué se hizo y por qué

Dos urgencias de la venta presencial de ferias del 16-nov.

**PR #96** (reemplaza al #95):
- Las cuentas creadas desde el panel nacen con el correo verificado; las ya creadas se reparan solas al inscribir el segundo factor (función `verificarCorreoPropio`, solo sobre quien llama y solo si su ficha existe, está activa y coincide el correo). Sin correo verificado no se podía inscribir la MFA.
- Aviso «usuario ya creado» en lugar de un «correo ya en uso» ambiguo; una cuenta de Auth sin ficha se reemplaza en vez de bloquear el alta; el botón Crear no envía dos veces.
- Vista de presentación (segunda pantalla): selector «Mostrar» (seguir al vendedor, un sector fijo o todos) y las cuatro tarjetas cuentan el mismo universo.

**PR #97**: anular y corregir una venta de varios puestos, de a un puesto. Antes el comprobante entregaba todos los puestos y la pantalla exige operar de a uno (el código de autorización va ligado a un puesto). Ahora hay un selector «Puesto para corregir o anular»; con un puesto no cambia nada.

## Evidencia verificada hoy

| Qué | Resultado |
|---|---|
| #96 | MERGED a `main` el 16-11 14:48 UTC, merge `349658e`; CI del PR verde (unitarios, funciones, reglas Firestore, emulador, build) |
| #97 | MERGED a `main` el 16-11 15:07 UTC, merge `a1d681c` |
| Despliegue | run 43893042100 («CI/CD Ferias Graneros», `workflow_dispatch` sobre `a1d681c`, 16-11 15:07 UTC): todos los jobs en éxito, incluidos las suites de pruebas completas y «Desplegar en Firebase (hosting + reglas)» |

## Cómo se comprobó

`gh pr view` y `gh run view`. Ojo con los rojos aparentes: el run del PR #97 (43892957075) y los runs automáticos de `push` aparecen «cancelled» y un job «Tests: failure»; es la cancelación por concurrencia al fusionar y encadenar el despliegue manual. El despliegue 43893042100 repite todas las pruebas sobre el mismo commit y pasó. Un despliegue manual anterior sobre `349658e` (run 43889726981) quedó cancelado, sustituido por el de `a1d681c`.

## No verificado por mí hoy

- Que las funciones y el hosting en Firebase sirvan efectivamente esta versión: no consulté Firebase; se apoya solo en el job de despliegue en éxito.
- El comportamiento en vivo (alta de usuario, selector de sector, anulación por puesto): sin prueba manual mía; el PR #97 declara test nuevo del comprobante y suite unitaria local verdes.

## Pendientes y riesgos

- El #97 se fusionó con su CI de PR cancelado; la cobertura vino del despliegue manual, que corre todo antes de publicar.
- Hay otras ramas de trabajo abiertas en el repo (diagnóstico de cuentas, carriles 2) con CI propio; no forman parte de este cierre y no las evalué.
