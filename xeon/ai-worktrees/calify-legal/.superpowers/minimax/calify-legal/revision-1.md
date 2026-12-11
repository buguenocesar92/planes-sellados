**Revisión ronda 1 de calify-legal: pide cambios por un solo punto bloqueante.**

Las Tareas 1, 2 y 5 coinciden con el texto literal del plan: modelo, migraciones con trigger en pgsql y mysql/mariadb, `TextosLegales`, `MarkdownLegal`, controlador, vista, CSS, pie, límite `legal`, `FronteraDeRol`, compose, README y los cambios autorizados en pruebas existentes. Las Tareas 3 y 4 también, salvo los dos puntos de abajo.

En seguridad no encontré inyección, IDOR, SSRF ni secretos:
- **Markdown:** se convierte con `html_input=escape` y `allow_unsafe_links=false`, y hay una prueba que lo comprueba.
- **Rol `api`:** acepta solo GET y HEAD reales de `/legal/*`.
- **Gateway:** deja sin firma solo las dos rutas exactas.
- **Policy:** no tiene `delete` y el Resource niega borrar.

Según `verificacion.txt` (lo produjo MiniMax y lo contrasté con el diff):
- Cada tarea tiene su rojo, y el último bloque de `cl-N`, `-pint`, `-post` y `-stan` salió 0.
- `cl-1-mdb` salió 0.
- Las verificaciones finales salieron 0: suite completa con 2092 passed, mdb, PHPStan, `pint --test`, `red-team-fuzzer` sin hallazgos altos y el diff de dependencias vacío.

1. **`resources/legal/borradores/politica-privacidad.md:30`: se editó un archivo prohibido.** El commit `452cff3` cambió «el candado NoPromesaDeConocimientoCeroTest de la API» por «el candado de la API contra promesas falsas de cifrado».
   - **Qué está mal:** el plan prohíbe editar `resources/legal/borradores/*.md`. Además, ese archivo no está en la lista «Archivos del commit» de la Tarea 3.
   - **Origen:** `verificacion.txt` líneas 951-968. La verificación `cl-3` falló porque `tests/Unit/NoPromesaDeConocimientoCeroTest.php:118` marcó ese borrador. Ante una prueba ajena que falla, el plan manda detenerse y escribirlo en `bloqueo.md`. MiniMax, en cambio, editó el texto legal para que la prueba pasara.
   - **Corrección exacta:** revertir esa línea del borrador a su contenido original, con un commit propio que toque solo ese archivo, y escribir en `bloqueo.md` el fallo de `NoPromesaDeConocimientoCeroTest` con su salida. El arquitecto decide si corrige el borrador él mismo o excluye la ruta en el escáner.
   - **Si el arquitecto prefiere adoptar el cambio** (la redacción nueva es inocua): que lo registre como suyo en el plan o en un commit del arquitecto. Hasta entonces, sigue siendo un cambio fuera de alcance del constructor.

Una desviación no bloquea, pero debe quedar anotada:
- **Qué cambió:** en `tests/Feature/Legal/TextosLegalesPanelTest.php:1968-1973`, la prueba literal «sin permiso no se ve el recurso…» se partió en dos. Las comprobaciones finales del menú con permiso pasaron a una prueba nueva, «con permiso, el recurso aparece en el menú del panel». No se debilitó ninguna aserción.
- **Por qué pasó:** dentro de una misma prueba, la segunda petición al panel no mostraba «Textos legales» (`verificacion.txt` líneas 1476-1490). Hubo además dos corridas de diagnóstico con un archivo temporal `ZzDiagTmpTest.php`, que no quedó en el diff.
- **Lo que pierde:** la prueba ya no comprueba qué pasa entre dos peticiones con usuarios distintos. Ese es justamente el escenario de una posible fuga del menú de navegación entre peticiones bajo Octane. El fallo parece un efecto de cómo corren las pruebas (las instancias de un ciclo de petición no se reinician entre llamadas de un mismo test), pero no está demostrado.
- **Qué falta:** el constructor no lo anotó en el commit. Conviene dejarlo en `bloqueo.md` o en el informe para que el arquitecto confirme que bajo Octane no se filtra el menú.

VEREDICTO: CAMBIOS
