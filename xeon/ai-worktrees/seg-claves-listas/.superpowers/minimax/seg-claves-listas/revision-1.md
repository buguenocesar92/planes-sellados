Revisé la entrega de MiniMax contra el plan sellado: el diff completo, los cinco commits y `verificacion.txt` entero. La apruebo sin cambios.

**Cumplimiento del plan, tarea por tarea**
- **Tarea 1 (tests en rojo):** los seis archivos nuevos son idénticos a los del plan. Las dos aserciones de `tests/js/mapa-recarga.test.js` y `tests/js/mapa-eventos-clave.test.js` cambian tal como se pidió. Los rojos fallan por las razones previstas y con los números del plan: `node --test` 6 de 8, Vitest 8 de 12, Pest 3 de 6, Playwright 2 fallos (panel con 0 filas, consola con 4 marcadores de 6). Ninguno falla por sintaxis o por montaje. El commit lleva las ocho rutas.
- **Tarea 2 (panel):** `datosRecargados()` devuelve `eventos: conClave(eventos)` y el docblock de `conClave()` quedó actualizado. `mapa-operativo.blade.php:236` usa `:key="evento.clave"`, con su comentario Blade encima. `mapa.js` no se tocó.
- **Tarea 3 (consola):**
  - `mapa-recarga.d.ts` declara las cuatro funciones que exporta el `.js`, con la firma exacta de `conClave` y la línea de cabecera.
  - Las tres pantallas importan `conClave` y usan `clave` como `key`.
  - En `MapaVivo.tsx:1031` el marcador pasa a ser `` `r:e:${evento.clave}` `` sobre `conClave(eventosHasta(...))`, una de las dos formas que el plan acepta.
  - `capas.recorrido.eventos` sigue llegando tal como vino; lo cobra uno de los tests nuevos.
- **Tarea 4 (widgets):**
  - Los `wire:key` de grabación y de tramo tienen el formato exacto, con `class` como primer atributo.
  - `TodoSobreEsteCaso::firmaDelEvento()` arma la firma con `clase`, `ts`, `titulo`, `procedimiento_id`, `foto.url` y `audio.url`, en un hash de 12 caracteres más el número de aparición. Deja fuera `detalle` y `autor`, sin `@phpstan-ignore`.
  - `ArmadorDeCronologia` no se tocó.
- **Tarea 5 (CHANGELOG):** la entrada está una sola vez, como primera bajo `### Corregido`.
- **Fuera de alcance:** respetado. No se tocó ningún PHP salvo `TodoSobreEsteCaso.php`, ni los tipos generados, ni `mapa.js`, `tsconfig` o `phpunit.xml`. Los commits no llevan ninguna atribución a IA.

**Verificación**
- En la primera pasada de la verificación final fallaron dos pasos: Vitest, con 11 errores «Timeout waiting for worker» y un fallo en `ModalDeMotivo`, y un `page.goto` que se colgó en `mapa-en-vivo-eventos-repetidos`. Leo los dos como falla de la máquina saturada y no del código, porque ni el worker de Vitest que no arranca ni la página que no responde tocan lo que cambió.
- Los dos se repitieron y quedaron en verde: Vitest 75 archivos y 739 tests, Playwright 14 de 14. La compuerta juzga la última corrida de cada par tarea-comando.
- Pest, PHPStan nivel 8 (sin errores), `tsc`, el typecheck de e2e y `red-team-fuzzer` salieron con 0.
- `universal-pattern-detector` dio 0 hallazgos altos. Su hallazgo medio está en `mapa.js:858`, un archivo que este cambio no toca, así que no corresponde arreglarlo acá.

**Seguridad:** no encontré inyección, IDOR, SSRF ni secretos. La clave de «Todo sobre este caso» es un hash sha1 recortado, así que las URLs de foto y audio no aparecen en el HTML.

Queda pendiente lo que el plan reserva al arquitecto: revisar en el navegador la consola y el mapa del panel, en escritorio y a 390 px, en claro y en oscuro.

VEREDICTO: APROBADO
