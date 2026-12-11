1. `src/services/api.ts:79-80`: `isGatewayUnauthorized` usa `failureCode`, por lo que un `401` de la API con `code: "unauthorized"` se clasifica erróneamente como rechazo del gateway y no cierra sesión. Debe aceptar únicamente `error === "unauthorized"` del cuerpo del gateway y añadir una regresión para el caso API.

2. `docs/FUNCIONALIDADES.md:73`: afirma que cualquier `401` cierra sesión, contradiciendo la excepción documentada en la línea 78 para `401` del gateway. Debe decir “un 401 de la API o 419”.

3. `src/services/mock.ts:32-59`: cambio fuera de alcance; la Tarea 1 pide usar `mock.register` como estaba, no alterar su persistencia. Además, ahora un registro con la bóveda bloqueada aparenta éxito y pierde silenciosamente el nombre. Debe revertirse este cambio y conservar la implementación original.

VEREDICTO: CAMBIOS
1. `src/services/api.ts:79-80`: `isGatewayUnauthorized` usa `failureCode`, por lo que un `401` de la API con `code: "unauthorized"` se clasifica erróneamente como rechazo del gateway y no cierra sesión. Debe aceptar únicamente `error === "unauthorized"` del cuerpo del gateway y añadir una regresión para el caso API.

2. `docs/FUNCIONALIDADES.md:73`: afirma que cualquier `401` cierra sesión, contradiciendo la excepción documentada en la línea 78 para `401` del gateway. Debe decir “un 401 de la API o 419”.

3. `src/services/mock.ts:32-59`: cambio fuera de alcance; la Tarea 1 pide usar `mock.register` como estaba, no alterar su persistencia. Además, ahora un registro con la bóveda bloqueada aparenta éxito y pierde silenciosamente el nombre. Debe revertirse este cambio y conservar la implementación original.

VEREDICTO: CAMBIOS
