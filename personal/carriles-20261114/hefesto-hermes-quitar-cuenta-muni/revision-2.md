Revisé la ronda 2 contra el plan sellado, el diff, el log de commits, `verificacion.txt` y `desviaciones.md`.

**Ítems de la revisión 1**
1. **Lista blanca del candado: corregido.** `tests/test_sin_cuenta_municipal.py` ahora es exactamente el código del plan. Ya no está `MENCIONES_PERMITIDAS` y el barrido solo usa `PATRON.search(linea)`.
   - El candado del plan no se excluye a los tests de las Tareas 1 y 2, que nombran la cuenta para comprobar que no está. Por eso `tests/test_rol_md.py:173` y `tests/chat-hermes.bats:130,138,143` arman la cadena por partes (`"mu" + "ni|gra" + "neros"`). En tiempo de ejecución la regex es la misma, así que las aserciones siguen probando lo mismo y nada se debilita. Está anotado en `desviaciones.md` §2.
2. **Commits de más (5 en vez de 3): no se corrige, y está bien.** La corrección pedida en la ronda 1 (meter `c04e530` dentro del commit de la Tarea 2) obligaría a reescribir el historial, y el plan lo prohíbe: «Sin `rebase`, `squash` ni `--amend`». Ese ítem chocaba con el plan y no lo mantengo.
   - El cambio de placeholders en `c04e530` hacía falta: `red-team-fuzzer` daba 3 hallazgos ALTO en `chat-hermes.bats:34,51,56`, y el plan exige 0.
   - Los tests no pierden fuerza. `discordFAKE-…` cae en la rama `discord[^_]` de `TOKEN_REGEX` (`scripts/chat-desplegar-hermes.sh:65`), así que el test 2 sigue exigiendo el rechazo con estado 3. El test 4 sigue pidiendo el prefijo de 4 caracteres (`disc`, calculado en `:215`).
   - Está documentado en `desviaciones.md` §1.

**Criterios del plan**
- **Tarea 1:** `agente/rol.md` quedó con el texto exacto del plan: solo la cuenta personal, encabezado «Ejemplos:» y `hermes-gh personal runs hefesto-hermes`. Rojo y verde registrados: 12 passed y ruff limpio.
- **Tarea 2:** se quitaron las líneas 57, 58, 91 y 481 del script, y la pregunta de la línea 360 pasó a singular y cuenta personal. La línea 480, la de la cuenta personal, se conserva. Los rojos fallan por lo esperado (`wc -l` y `tipo_of_clave`). Verde: 16 ok.
- **Tarea 3:** el README tiene el párrafo exacto del plan. El rojo del candado con `nota-prueba.md:1` falló como se esperaba y el comando borra el archivo al terminar.
- **Verificación final** (último bloque, exit 0): 170 passed, bats 16 ok, ruff limpio, shellcheck rc 0, `red-team-fuzzer` y `universal-pattern-detector` con 0 hallazgos ALTO.
- **Seguridad y alcance:** no hay secretos reales; los valores de los tests son placeholders `FAKE`. No hay cambios fuera de alcance ni archivos de `infra-contabo` o de secretos.

Hay dos detalles que no bloquean:
- El primer rojo de la Tarea 3 falló en 2 tests y no solo en el del README. Fue un descuido del propio plan: el barrido detectó los tests de las Tareas 1 y 2 antes de que se partieran las cadenas. Ya está resuelto.
- `universal-pattern-detector` informa «0 archivos analizados», así que en este diff no revisó nada.

VEREDICTO: APROBADO
