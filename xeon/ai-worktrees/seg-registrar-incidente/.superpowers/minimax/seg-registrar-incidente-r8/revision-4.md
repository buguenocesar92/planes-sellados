La ronda 4 cumple el plan: el spec vuelve a compilar y no hay nada que corregir.

**Tarea 1.** El cambio está en `e2e/tests/consola-sala-registrar-incidente.spec.ts:26`: `test.use({ bypassCSP: true, contextOptions: { reducedMotion: 'reduce' } })`. Es una de las dos formas que permitía el plan, porque `reducedMotion` es una opción del contexto del navegador. Se actualizó el comentario de las líneas 18–25 para explicar la elección. No se tocó nada más del spec.

**Verificaciones.** Contrasté `verificacion.txt` con el diff y cuadra:
- **Rojo previo:** `cd e2e && npx tsc --noEmit -p .` sale con exit=1 y muestra el TS2353 en `(25,29)`, que es justo la línea que cambia el diff.
- **Verde:** el mismo comando, idéntico, sale con exit=0, tanto en la Tarea 1 como en la final.
- **Listado de casos:** `~/bin/carga-segura seg-reg-e2e -- npx --prefix e2e playwright test --list …` falló en sus primeros intentos por el sistema de archivos de solo lectura y el bus de usuario. El último intento con el comando exacto del plan sale con exit=0 y lista los 6 casos del spec.
- **Escáner de seguridad:** `red-team-fuzzer .` sale con exit=0, sin hallazgos altos ni medios.
- **Escáner de patrones:** `universal-pattern-detector --with-semgrep .` falló varias veces porque semgrep no podía escribir en `~/.semgrep`, que es de solo lectura. Al final hay una corrida con el comando del plan sin modificar que sale con exit=0, con 0 altos, 0 medios y 43 bajos; los 43 bajos son de archivos anteriores, no de este diff.
- **Corridas interrumpidas:** las que quedaron a medias están marcadas como `RETIRADO`, con nota.

**Alcance.** El commit solo toca ese archivo (3 líneas añadidas, 2 quitadas) y el mensaje coincide con el del plan. No cambia código de la app ni otros specs.

**Seguridad.** No aplica: es una opción de prueba que solo afecta al navegador de pruebas. No hay secretos en el diff.

VEREDICTO: APROBADO
