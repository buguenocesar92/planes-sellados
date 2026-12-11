# ferias-api-graneros: contacto-por-rut

Fecha: 2026-11-23. Estado: **en producción**.

## Qué se entregó

`POST /api/v1/ferias/{feriaId}/contacto-por-rut` (`ferias.panel.contacto-por-rut`): dado un RUT en el cuerpo, devuelve
el contacto de la inscripción de esa feria que admite una venta, para autollenar el formulario de venta del panel.

- PR a develop: #126 (merge `013c5fa`). Commits: `751270a` (endpoint) y `e6939c8` (endurecimiento).
- Release develop → main: #127, merge `ac171d419ffe1d6447874f729fb83c8de0a84e86`, 10:50.
- CI de main (run 45187851527) en verde 11:36; Despliegue (run 45196054437) en verde, instalado 11:46 (hora de Chile).
- Devolución de main a develop: PR abierto, pendiente de su CI (sin cambios de contenido).

## Contrato vigente

- Cuerpo `{"rut": "12.345.678-5"}`; se normaliza y se valida el dígito verificador (inválido: 422 `validacion`).
- 200 encontrado: `{"ok":true,"encontrado":true,"inscripcionId","nombrePersona","telefono","email","giro","direccion",
  "comunaOrigen","tipoProcedencia","edad","genero"}`, ausentes como `null`. 200 no encontrado: `{"ok":true,"encontrado":false}`.
- 401 sin token, 403 `sin_permiso`, 404 `feria_no_existe`, 429 `limite` con `Retry-After`, 503 `servicio`.

Diferencias con el contrato pedido al inicio:

1. La respuesta lleva además `ok` (envoltorio de todas las rutas del panel). El front ya lo contempla.
2. Quién puede: rol `devs`, `admin` o `vendedor` **y** permiso `ventas` (un admin sin «Registrar Ventas» recibe 403).
   La lista vive en `FuncionarioDeFeria::ROLES_CONTACTO_POR_RUT` y `PERMISO_CONTACTO_POR_RUT`.
3. Topes por funcionario: 120 por hora y 500 por día (no 30 por minuto), y 30 búsquedas sin resultado por hora que
   cortan toda búsqueda hasta vencer. Además rige el límite previo por IP de las rutas del panel.
4. Solo inscripciones `pendiente` o `asignado` (las mismas del endpoint hermano). No devuelve «por confirmar», lista de
   espera, rechazadas, duplicadas ni reemplazadas.
5. Feria inexistente: 404 `feria_no_existe`.

## Cómo busca

Usa el índice de RUT que ya existía (`ferias/{f}/rutIndex/{hmac}`), bajo la feria de la ruta: sin consultas nuevas a
Firestore y sin forma de alcanzar otra feria. Comprueba que el RUT del documento sea el pedido. Traza
`buscar_contacto_por_rut` con funcionario, rol, vía, feria, huella HMAC del RUT, resultado e id de inscripción; nunca el
RUT ni datos de la persona. Sin traza no hay datos (503). Sin migraciones ni variables de entorno nuevas.

## Verificación

- Pest: 4.725 pasan en la suite completa local (60 omitidos); 39 casos propios del endpoint. PHPStan nivel 8, Pint,
  red-team-fuzzer y universal-pattern-detector en verde. Revisión del arquitecto: aprobada (Claude Opus; Copilot sin cuota).
- CI del Xeon en verde en el PR, y en main antes del despliegue.
- En vivo (11:46): `POST …/contacto-por-rut` sin token y con token inválido responde 401 `no_autorizado` con
  `Cache-Control: no-store` (antes del despliegue: 404). `/up` 200.

## Sin probar o pendiente

- El 403 y la respuesta con datos no se probaron en vivo: requieren una sesión real. Están cubiertos por tests.
- Depende de que el índice de RUT esté completo en la feria: una inscripción antigua sin índice no aparece (el front
  cae a escritura manual).
- El tope de 30 búsquedas sin resultado por hora puede cortar a un vendedor que atiende a muchos compradores no
  inscritos; el front muestra el aviso de límite y se sigue a mano. Conviene mirar la traza los primeros días.
- El límite previo por IP (compartida en la municipalidad) es común a las rutas del panel.
- El release llevó también lo que estaba en develop sin publicar: #106, #124, #125 y ajustes de Sanctum y de límites.
- El merge a main no pasó por `mavis-main-gate`: en esta sesión `gh` resolvía a `~/.local/bin/gh` y no al shim.
- Constructor: MiniMax se detuvo a pedido de César y construyó Fable (`claude -p`) sobre el plan sellado.
