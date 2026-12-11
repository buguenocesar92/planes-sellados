# Triage de la crítica de Codex hecha después del sellado (4-dic, plan sha256 f5dc2d31…, HEAD cc62eed)

Como el plan r2 ya está construido, las objeciones reales se corrigen en un plan r3 (`arcop-acreditacion-path-r3`).
Lo construye Codex, porque es zona sensible.

| # | Veredicto | Motivo |
|---|---|---|
| 1 | No aplica | Los rojos se corrieron contra la base 3100f62 antes de construir. Que hoy salgan verdes es lo esperado en una crítica posterior al sellado. |
| 2 | No aplica | Las líneas cambiaron porque ya se construyó. El r3 cita contra cc62eed. |
| 3 | **Real (seguridad)** | `rutaDeAcreditacion()` (CreateSolicitud.php:148-164) devuelve la ruta aunque actúe el titular. Una ruta de un archivo huérfano que pasa `motivoDeRechazo` puede quedar en la fila del titular. Corrección del r3: si `exigeAcreditacion()` es falso, se descarta toda ruta. El test usa una credencial válida y una ruta existente inyectada. |
| 4 | **Real, fuera de este repo** | La retención y la bitácora de `hefesto/laravel-shared` pueden borrar una ruta contaminada. Hace falta un plan propio en shared. Es una decisión de alcance: se consulta con dev-8e. |
| 5 | Real | Todos los comandos Pest llevan `--fail-on-incomplete --fail-on-skipped`. |
| 6 | Real | Los rojos y los verdes usan filtros exactos, y se cuenta con `--list-tests`. |
| 7 | Real | El repo pasa a ser Hefesto-spa/hefesto-laravel-ui; se toma del remoto, no a mano. |
| 8 | Real | En el final remoto, `name,bucket` y el job de bancos, si existe en ci.yml, debe dar `pass`. Si ci.yml no tiene job de bancos, se declara. |
| 9 | Real | En cada caso contaminado, `Supresiones::aplicar()` debe no invocarse (`shouldNotReceive` o un doble con centinela). |
| 10 | Real | En la fila sana: una sola llamada al módulo, estado resuelto y el borrado que se espera. |
| 11 | Real | `yaLaUsaOtraFila()` se prueba con sus cuatro columnas. |
| 12 | Real | `delete() === false`: log sin la ruta, aviso correcto y estado limpio. |
