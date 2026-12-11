Revisé el diff, el plan y `verificacion.txt` contra cada criterio. No encontré nada que bloquee la entrega.

**Tarea 1:**
- Las cuatro funciones puras siguen el plan al pie de la letra: mismos mensajes, mismo orden de las comprobaciones y el mismo algoritmo para esperar a que el PID se asiente.
- Agregó `matarGmsEnS` con rango 0–3600 y la validación «tiene que caer dentro del recorrido». La variable vacía vale 0 mediante `segundos()`.
- El test existente solo ganó `matarGmsEnS: 0`.
- `verificacion.txt` trae el rojo real (27 fallos por «is not a function» o propiedades `undefined`) y después el verde (65/65).

**Tarea 2:**
- `dispositivo.ts`: `pidDe` es exactamente el cuerpo del plan, sin `try/catch`, y `procesoDeLaApp()` no se tocó. En `matarPlayServices` el éxito se decide por el PID: primero `am crash`, luego `su 0 kill`, revisando cada 500 ms hasta unos 10 s.
- `beforeAll`: `test.setTimeout(420_000)` es la primera sentencia y el comentario va en la línea siguiente. El calentamiento va después de `abrirLaApp()`, y la app se relanza solo si `procesoDeLaApp() !== webview.pid()`.
- Medición:
  - `pidGmsInicio` se lee antes de apagar la pantalla.
  - La rama que mata Play Services va dentro del `Promise.all`, con la condición `P.matarGmsEnS > 0`.
  - `pidGmsFin` se lee en la línea del `estadosDoze.add`, después del drenaje y antes de `salirDeDoze()` (`rastro-pantalla-apagada.spec.ts:467`).
- La guarda está en `rastro-pantalla-apagada.spec.ts:527`, después del log `RASTRO filas` y antes del diagnóstico. Se borró la aserción de Doze suelta. El mensaje de pérdidas es el del plan, sin coordenadas, y la aserción sigue siendo `toEqual([])`.
- Candado de la integración: cubre todos los puntos del 9 y se vio en rojo antes de tocar el spec (6 fallos), luego en verde (72/72).
- Pest: agregó la variable al `foreach` y comprueba el valor exacto `'${{ inputs.rastro_matar_gms_en_s }}'`, además del input con `type` `string` y `default` `''`. `Yaml` ya estaba importado. Este test no corrió en local porque el constructor no tiene Docker; queda para el job Pest de GitHub.
- `ci.yml`: el input va solo por `env:` en los dos pasos del emulador y nunca dentro de un `run:`, así que no hay inyección.

**Verificaciones del plan:** Vitest, `tsc --noEmit` y `actionlint` terminaron con salida 0 en su último bloque. Los dos escáneres no reportan hallazgos altos ni medios; sus 4 avisos bajos son de tamaño de archivo y de un método largo que ya existía.

**Fuera de alcance, pero justificado:** el commit 4ab12fe2 cambia otra parte de `ci.yml`, cosa que el punto 10 del plan prohíbe: reemplaza `ls -d …/build-tools/*/` por `find … -mindepth 1 -maxdepth 1 -type d`. Hacía falta porque `actionlint` estaba en rojo por SC2012 y el plan exige `actionlint` en verde. El resultado es el mismo: con `ls` la ruta terminaba en barra, con `find` no, y `"$BT/aapt2"` funciona igual en los dos casos. Va en un commit aparte cuyo mensaje explica el motivo.

**Riesgo menor, sin cambio pedido:** si `matarPlayServices()` no logra matar el proceso, lanza su propio error dentro del `Promise.all` en vez de pasar por la guarda. Es lo que el plan especifica. Solo afecta la corrida de reproducción del punto 4 de la aceptación; ahí el rojo esperado es «Play Services se reinició durante la medición», no ese error.

Falta la aceptación en GitHub, que te corresponde a ti como arquitecto tras publicar la rama: Pest del PR, 5 corridas verdes del job del emulador y 1 roja con `rastro_matar_gms_en_s=8`.

VEREDICTO: APROBADO
