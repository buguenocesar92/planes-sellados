1. `gateway-go/internal/config/config_test.go:398` — Si falla una validación de cabecera, `cfg=%+v` puede imprimir `HMACSecret` en la salida del test. Corrección: no serializar `cfg`; reportar solo el nombre del caso.

2. `gateway-go/internal/config/config_test.go:383-403` — Las pruebas no verifican que el error no repita el valor recibido de `HEFESTO_GW_HMAC_HEADER`, criterio explícito del plan. Corrección: añadir un caso con valor centinela y asertar que `err.Error()` no lo contiene.

VEREDICTO: CAMBIOS
1. `gateway-go/internal/config/config_test.go:398` — Si falla una validación de cabecera, `cfg=%+v` puede imprimir `HMACSecret` en la salida del test. Corrección: no serializar `cfg`; reportar solo el nombre del caso.

2. `gateway-go/internal/config/config_test.go:383-403` — Las pruebas no verifican que el error no repita el valor recibido de `HEFESTO_GW_HMAC_HEADER`, criterio explícito del plan. Corrección: añadir un caso con valor centinela y asertar que `err.Error()` no lo contiene.

VEREDICTO: CAMBIOS
