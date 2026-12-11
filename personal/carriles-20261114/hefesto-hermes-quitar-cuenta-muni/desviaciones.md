# Desviaciones — quitar-cuenta-muni

## 1. Commit c04e530 (`tests/chat-hermes.bats`, líneas 34, 51, 56, 58)
- Cambió cuatro líneas de tests preexistentes (2 y 4 del bats): el valor falso `xoxb-FAKE-1234567890` pasó a `discordFAKE-1234567890` (y su variante `-secreto-largo`), y el prefijo esperado `xoxb` pasó a `disc`.
- Motivo: el escáner estático (`red-team-fuzzer`) marcaba como ALTO esos valores falsos, que ya existían antes de este trabajo.
- Ninguna aserción cambió de semántica (verificado leyendo `git show c04e530`): el test 2 sigue exigiendo status 3 y «parece un token» sin modificar `estado.env`; el test 4 sigue exigiendo que no aparezca el valor completo, que aparezca el prefijo de 4 caracteres, la elipsis y la etiqueta del hash. Solo cambió el literal del placeholder.
- Se conserva como commit aparte: no se reescribe historia (sin rebase, squash ni --amend).

## 2. Candado sin lista blanca
- `tests/test_sin_cuenta_municipal.py` vuelve al contenido exacto del plan (solo `PATRON.search(linea)` y exclusión de directorios).
- Los tests vivos que nombran la cuenta para comprobar su ausencia (`tests/chat-hermes.bats` tests 15 y 16, `tests/test_rol_md.py::test_rol_solo_conoce_la_cuenta_personal`) arman la cadena prohibida por partes en tiempo de ejecución; las aserciones son las mismas.
