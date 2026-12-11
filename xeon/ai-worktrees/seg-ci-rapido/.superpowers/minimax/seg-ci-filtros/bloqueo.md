# Bloqueo de la Tarea 1

La verificación exacta del plan no terminó con código 0. La etapa de Pest pasó
(436 tests, 3131 aserciones), pero `node --test tests/js/*.test.js` falló antes de
continuar con Pint y el lint de workflows porque el entorno no tiene estas
dependencias:

- `@capacitor/preferences`, importada por `resources/app-terreno/api.js`.
- `demo-engine`, importada por `demo.config.mjs`.

La salida fue `ERR_MODULE_NOT_FOUND`. El plan dice que esta etapa debe pasar sin
`node_modules`, mientras que «Fuera de alcance» prohíbe `npm install`/`npm`.
No se puede obtener el código 0 sin resolver esa contradicción externa. Se
detiene la Tarea 1 aquí, sin commit ni push.
