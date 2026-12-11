# Revisión ronda 2: cotizaciones-mvp

Los ítems de la revisión 1 están resueltos: la tarea 4 ya está en verde (última corrida, 15/15) y el árbol está limpio. Las tareas 1 a 5 cumplen sus criterios de aceptación en el código. Quedan pendientes un cambio fuera de alcance, la tarea 6 sin evidencia del sha y la verificación final incompleta.

1. **Cambio fuera de alcance: se tocó el job `coolify`.** Afecta a `.github/workflows/desplegar.yml:9-14, 22, 30, 38-86`, al archivo nuevo `scripts/coolify-despliegue.sh` (1-272), a `tests/workflow-coolify.test.mjs` y a las secciones «Cómo se maneja el token de Coolify», «La política del destino» y «El runner self-hosted» de `docs/DESPLIEGUE.md`. Lo trajeron los commits 944fae4 y 368c4f5.
   - El plan es explícito. La tarea 5 dice «Esta tarea no cambia el workflow», y Fuera de alcance dice «El job `coolify` … No se toca».
   - Además, el script y la documentación citan como fuente un `scripts/estado-coolify.sh` (sha `aef98d29…`) que no existe en el repo. El test `la política del destino es la del guion canónico` solo busca ese sha en un comentario, así que no prueba nada.
   - **Corrección:** revertir 944fae4 y 368c4f5 en esta rama (`git revert 368c4f5 944fae4`). `desplegar.yml` debe quedar igual que en la base, y deben desaparecer `scripts/coolify-despliegue.sh`, `tests/workflow-coolify.test.mjs` y esas secciones de la documentación. Si se quieren estas mejoras de seguridad, van en un plan propio.

2. **Tarea 6: el sha del guard no es el del plan y no hay evidencia de que sea copia exacta.**
   - El plan fija sha256 `d87d5bfd3440c4ae67c2c4899c83ebcbd3746dd9d3ca7e085396be992c035f9d`, copiado de `hefesto-boveda-vaultwarden-sqlite/scripts/tls_destino.sh`. En cambio, `docs/TLS.md:5` declara `233cd373…`.
   - `verificacion.txt` no tiene ningún `sha256sum`. Queda sin demostrar el criterio «byte a byte el guard canónico (sha256 comprobado)».
   - **Corrección:** registrar con `bash $S/verificar.sh cotizaciones-mvp 6 'sha256sum scripts/tls_destino.sh ../../hefesto-boveda-vaultwarden-sqlite/scripts/tls_destino.sh'` que los dos hashes son iguales. Si el origen ya no es `d87d5bfd…`, dejar en `docs/TLS.md` el sha real y la ruta exacta de origen.

3. **Tarea 6: las pruebas de «BLOQUEA» pasan aunque no exista el guard.** Están en `tests/tls_destino.bats:24-36`. En la corrida en rojo, las pruebas 2, 3 y 4 salieron `ok` sin el guard, porque `sh <archivo inexistente>` también sale distinto de 0. No demuestran que el guard bloquee.
   - **Corrección:** en esas tres pruebas, cambiar `[ "$status" -ne 0 ]` por `[ "$status" -eq 1 ]`, que es el código de rechazo del guard (el 2 es de uso incorrecto y el 127 de archivo inexistente). Agregar además `[[ "$output" == *"ERROR"* ]]`.

4. **Tarea 3: se reemplazó un test de aceptación del plan y el criterio quedó sin cubrir.** En `tests/buscador.test.mjs:39-44` se sustituyó la prueba del plan `el buscador no indexa el RUT`, que buscaba `/rut/i` en el fuente. Hoy ningún test garantiza el criterio «`lib/buscador.ts` no menciona `rut` en ninguna forma».
   - **Corrección:** conservar la prueba de comportamiento nueva y agregar la del plan tal cual: `assert.equal(/rut/i.test(readFileSync(new URL('../lib/buscador.ts',import.meta.url),'utf8')),false,...)`.

5. **Falta parte de la verificación final del plan.**
   - No hay evidencia de la verificación visual en vivo con Playwright: marca aplicada, texto de privacidad visible, `Enter` que abre y `Esc` que cierra, anillo de foco y contraste por píxel. Tampoco consta la ruta de las capturas en `~/Dev/reports/personal/capturas/`.
   - El commit 3799b55 dice que se comprobó en el navegador, pero esa comprobación no está registrada.
   - **Corrección:** correr la verificación Playwright con `verificar.sh … final` y dejar en `verificacion.txt` el comando, su código de salida y la lista de capturas generadas.

VEREDICTO: CAMBIOS
