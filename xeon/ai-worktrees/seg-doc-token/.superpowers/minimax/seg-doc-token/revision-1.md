Revisión ronda 1 — `seg-doc-token`: la entrega cumple el plan.

**Contraste contra el plan**

- **Tarea 1.1** (`docs/PENDIENTE.md:1203`): el ítem queda tachado y seguido de «— **RESUELTO** en la 1.3.11 (`a4e37d7e`, PR #380)…» con el texto del plan literal. Se conserva la oración de revocar el token, rotar la contraseña o quitar el rol.
- **Tarea 1.2** (antes `docs/PENDIENTE.md:1312-1313`): el ítem «Sigue abierta la del token de terreno sin cifrar…» está borrado; la lista termina en el ítem de preguntas frecuentes (línea 1307).
- **Tarea 1.3 y fuera de alcance**: el diff toca solo `docs/PENDIENTE.md` (1 inserción, 7 borrados), en un commit con el mensaje exacto del plan. Sin código, tests ni CHANGELOG.
- **Seguridad**: cambio de documentación, sin secretos ni valores sensibles en el texto.

**Verificaciones (`verificacion.txt`, contrastadas con el diff)**

- El `grep -c "token de terreno sin cifrar"` sale rojo antes (exit 1) y verde después (exit 0). Es coherente con el archivo: la frase que queda es «se guarda sin cifrar», que no empareja.
- `DocumentacionAlDiaTest` sale con exit 0 en tarea 1 y en final (16 aserciones). Los 8 avisos son el `file_get_contents` del `.env` que falta en el worktree, no una regresión.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` salen con exit 0 y sin hallazgos.
- Todos los bloques tienen inicio y fin, y los comandos coinciden con los del plan.

**Observaciones no bloqueantes**

- El tachado cubre solo la parte en negrita y deja fuera la referencia `(resources/app-terreno/api.js:13,141-148)`. El plan pedía tachar la primera oración; el sentido queda claro igual.
- La línea 1203 va en un solo renglón largo, mientras el resto del archivo corta a unas 115 columnas. Es estilo, no criterio del plan.

No verifiqué de forma independiente que `a4e37d7e`, el PR #380 y los tests nombrados existan; el texto es el que dicta el plan sellado.

VEREDICTO: APROBADO
