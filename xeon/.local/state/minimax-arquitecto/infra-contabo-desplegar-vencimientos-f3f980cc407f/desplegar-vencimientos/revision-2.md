Terminé de contrastar el plan, el diff y `verificacion.txt`; este es el resultado de la ronda 2.

El ítem de la revisión 1 (verificación de la tarea 2 en rojo por SC1091) está corregido: el comando exacto del plan aparece con `exit=0`. Todas las verificaciones del plan (tareas 1 a 5 y `final`) figuran en verde con el comando esperado. Los contratos de llamadas, alertas, `vencimientos.json` y el cableado del rol coinciden con el plan. Quedan dos problemas de código:

1. **`roles/alertas/files/alerta-certificados:87` (caché en `:45-67`) — un nombre repetido se consulta más de una vez.**
   - **Qué está mal:** la Tarea 2 exige que «un nombre repetido en la misma pasada se consulta una vez». `vmedido=$(venc_cert_publico "$vnombre")` corre la función en un subshell, así que lo que escribe en `CACHE_CERT` se pierde y cada repetición vuelve a lanzar `s_client` (hasta 20 s cada una). Ningún test lo cubre.
   - **Corrección:**
     - Que `venc_cert_publico` deje el resultado en una variable global (p. ej. `VENC_MEDIDO`) en vez de imprimirlo, y llamarla sin `$(...)`: `venc_cert_publico "$vnombre"; vmedido=$VENC_MEDIDO`.
     - Agregar al final de `tests/vencimientos.bats`, con rojo y verde registrados en la tarea 2:
       ```bash
       @test "certificados públicos: un nombre que declaran dos islas se consulta una sola vez" {
         cert_de compartido.hefesto-studio.cl 90
         ALERTAS_VENCIMIENTOS_ISLAS='uno|compartido.hefesto-studio.cl@borde| dos|compartido.hefesto-studio.cl@tunel|' run publicos
         [ "$status" -eq 0 ]
         [ "$(grep -c '^openssl s_client ' "$STUB_LOG")" -eq 1 ]
         jq -e '.detalle.certificados[0].entrada == "borde" and .detalle.certificados[0].dias >= 89' "$HEFESTO_ESTADO_DIR/uno/vencimientos.json"
         jq -e '.detalle.certificados[0].entrada == "tunel" and .detalle.certificados[0].dias >= 89' "$HEFESTO_ESTADO_DIR/dos/vencimientos.json"
       }
       ```

2. **`roles/alertas/files/alerta-dominios:45-48` — `ALERTAS_DOMINIOS_MANUAL` no se valida y una entrada mal escrita puede abortar el script.**
   - **Qué está mal:** la Tarea 3 pide validar esa variable y que el script nunca salga ≠ 0. Una entrada con clave vacía (`=2027-01-01`) llega a `MANUAL[""]=…`; por lo que sé de bash eso da «bad array subscript» y con `set -e` corta toda la pasada (no lo ejecuté: el test de abajo lo confirma en rojo).
   - **Corrección:**
     - Antes de asignar, descartar la entrada si la clave no es un dominio válido: `venc_nombre_valido "${par%%=*}" || continue`.
     - Agregar un test (rojo y verde en la tarea 3) con `ALERTAS_DOMINIOS_MANUAL="=2027-01-01 hefesto-studio.cl=$fecha"` y la ficha `portal|hefesto-studio.cl@borde|hefesto-studio.cl`. Debe afirmar `status` 0 y `DOMINIO_POR_VENCER … origen=manual` para `hefesto-studio.cl`.

Tras ambos cambios, volver a registrar todas las verificaciones sobre el último commit. Las de esta ronda se corrieron antes del commit `8857fba`. Los dos escáneres deben registrarse también con el número de tarea (5), como pide el anexo del coordinador; hoy solo están con `final`.

Dos desviaciones del plan que acepto y no requieren cambio:
- **`tests/alertas-envio.bats:456`:** se tocó fuera de los dos puntos permitidos, pero el propio plan lo fuerza al agregar tipos a `alertas_envio_inmediatas`. La aserción se amplió, no se rebajó, y quedó explicado en el commit.
- **Rechazo de IP literal como servidor RDAP** (`alerta-dominios:31-36` y su test): es más estricto que la regex del contrato, va en la dirección segura y está documentado en el README.

En seguridad no encontré inyección, SSRF ni secretos: `curl` y `openssl` solo reciben hosts validados o de configuración fija, no se siguen redirecciones y la respuesta RDAP no se registra.

VEREDICTO: CAMBIOS
