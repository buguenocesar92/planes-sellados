**Revisión ronda 1 — `buscador-enmascara`**

Sin ítems de cambio: la implementación cumple el plan sellado en sus dos tareas.

**Contraste diff ↔ plan**
- `app/Privacidad/BuscadorDePersonas.php:41,47` — las constantes `MINIMO_PARA_MOSTRAR_LA_COLA` y `RUN` son literales al plan.
- `app/Privacidad/BuscadorDePersonas.php:73` — la etiqueta usa `documentoEnmascarado()`.
- `app/Privacidad/BuscadorDePersonas.php:88-111` — el método es idéntico al de la Tarea 2 y `use App\Helpers\RutHelper;` ya no está.
- `buscar()` (consulta), `encontrar()`, `comoSeBusca()` y `MAXIMO` no cambiaron.
- `tests/Feature/BuscadorDePersonasEnmascaraTest.php` — las cinco pruebas de la Tarea 1 están intactas y el dataset de 12 casos de la Tarea 2 es exacto, con `// gitleaks:allow` en las líneas con RUN ficticio.
- Recorrí a mano los 12 casos del dataset contra el código y todos dan el valor esperado.

**Tests**
- Las aserciones son `toBe` sobre la etiqueta completa, así que detectan cualquier desviación de formato.
- La búsqueda por RUN completo sigue cubierta: `scopePorDocumento` no se tocó (`app/Models/Persona.php:81`).

**`verificacion.txt` contrastado con el diff**
- Rojo de la Tarea 1: 4 fallan y la 5.ª pasa, exactamente lo esperado.
- Rojo de la Tarea 2: 8 fallan, entre ellas las tres exigidas (`•••123`, `•••321`, `•••B12`), con salidas coherentes con el código de la Tarea 1.
- Hay una corrida intermedia de la Tarea 1 con `exit=2` (`RutHelper` no encontrado, por el `use` que quitó el hook de formato). Se corrigió y se repitió en verde con el mismo texto de comando; no es un ítem.
- Bloque final, posterior a la Tarea 2: Pest de la tarea 26 pasan, `--filter=Arcop` 21 pasan, PHPStan sin errores, Pint pasa, `red-team-fuzzer` y `universal-pattern-detector` sin hallazgos; todos con `exit=0`.

**Seguridad**
- No hay consulta nueva ni entrada de usuario nueva; el `like` existente va parametrizado y la clave de la opción sigue siendo el id.
- El vector del diagnóstico queda cerrado en el selector: ya no se puede copiar el documento ni enumerar RUN por apellido.
- No hay secretos en el código.

**Alcance y commits**
- Dos commits (`aaa2a8f`, `eeff699`) con los mensajes del plan, sin atribución a IA, y solo los dos archivos permitidos.

**Observaciones no bloqueantes (fuera de este plan)**
- La máscara está duplicada a mano respecto de `Muni\Ui\...\DocumentoEnmascarado::de()`, que aún no se publica. Cuando salga `laravel-muni-ui` 0.23.2 conviene delegar en el paquete o agregar un test candado que compare ambas salidas.
- Un RUN guardado con espacios alrededor del guion («12.345.678 - 5») cae a `•••`: es seguro, pero no distingue homónimos.

VEREDICTO: APROBADO
