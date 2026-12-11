# Bloqueo Tarea 3 (no detiene el carril)

Test `en producción la cookie es Secure` (tests/Feature/Tema/GuardarTemaTest.php:90-96) falla con 419 en vez de 204:
`app()->detectEnvironment(fn () => 'production')` hace que `PreventRequestForgery::runningUnitTests()` deje de ser true
y la petición `postJson` sin testigo ni `Sec-Fetch-Site` es rechazada por CSRF antes de llegar al controlador.
Las otras 23 pruebas del archivo pasan. Arreglo sugerido al arquitecto (cambia la aserción, por eso no lo hice):
añadir `->withHeader('Sec-Fetch-Site', 'same-origin')` a esa petición. El código del controlador (`secure: app()->isProduction() ? true : null`) es el del plan.
