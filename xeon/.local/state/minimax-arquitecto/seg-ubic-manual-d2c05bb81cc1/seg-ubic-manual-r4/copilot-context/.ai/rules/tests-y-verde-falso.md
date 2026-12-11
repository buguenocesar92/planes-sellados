---
paths:
  - 'tests/**'
  - 'e2e/**'
---

# Verde falso

## Nunca dos procesos de Pest contra `sistema_test` a la vez

Da ~102 fallos de deadlock que parecen regresiones y no lo son. Si otra sesión está
corriendo la suite, espera o usa una base propia.

## `Livewire::test()` deshabilita TODO el middleware

Envuelve el POST a `/livewire/update` en
`temporarilyDisableExceptionHandlingAndMiddleware()`: **ningún middleware propio corre**. Una
prueba que use ese helper para comprobar que un middleware hace algo pasa en verde sin
haberlo ejercitado nunca. Para probarlo: colgar el middleware de la ruta real y despachar con
`$this->postJson()`. Y sin `->middleware('web')` en la ruta del test, las cabeceras de
seguridad (`CabecerasDeEndurecimiento` + `AddCspHeaders`) no corren.

## La suite corre un solo ciclo de vida: no reproduce Octane

Bindings `scoped` que Octane descarta, singletons que sobreviven y
`register_shutdown_function` —que bajo FrankenPHP **no corre por petición**, porque el worker
es un script de larga vida— pasan en verde acá y fallan en el navegador. La liberación «al
terminar el request» va con `app()->terminating(fn () => …)`. Para simular el descarte:
`app()->forgetScopedInstances()` antes de resolver.

## Los datos sembrados tienen que poder delatar el defecto

Un desfase horario se detecta por el **patrón real** (picos a las 8 y las 17 h); con datos
sembrados alrededor del mediodía habría pasado por bueno. Cuando pruebes algo temporal,
siembra en los bordes del día, y congela la hora con `travelTo()` en vez de calcular contra
`now()` — hubo CI que fallaba los primeros días del mes.

## `expect(...)->toContain($x, 'mensaje')` NO falla nunca

El segundo argumento de `toContain()` es otro valor a buscar, no un mensaje: el candado queda
siempre verde. Si un candado nunca ha fallado, revísalo revirtiendo el fix que debería
detectar.

## Prueba el efecto, no el permiso

Con el `Gate::before` de `super_admin`, `$usuario->can(...)` en verde no dice nada sobre la
regla de negocio. Afirma que el registro sigue ahí.

## Lo que no se ve en el navegador no está probado

Cuatro de los defectos del bloque E —widget que no escuchaba el evento, `wire:ignore` que
congela, tabla comprimida, coordenadas arruinadas en el CSV— aparecieron **mirando la
pantalla o el archivo generado**, con la suite entera en verde.
