**Revisión de `banco-linea-sistema-evidencia` (ronda 1): sin cambios que pedir; el código y la evidencia cumplen el plan.**

**Diff contra el plan.** El diff abarca `4a9bf5b..3a48d67`, un solo commit (según `log.txt`), y solo toca dos archivos de prueba: `tests/LineaOriginalNavegadorTest.php` y `tests/navegador/linea-original.py`. No hay nada fuera de alcance: ni `.github/`, ni código de producción, ni CSS.

**Corrección de lo que cambió:**
- **`ESPERADO["ui-sistema"]`** queda solo con `light` y `dark` (`tests/navegador/linea-original.py:61`). El comentario de las líneas 54-57 explica el porqué, y el docstring también se actualizó.
- **El salto** es la primera línea del bucle de esquemas (`linea-original.py`, el bloque que el diff agrega cerca de la línea 427). Como `PAGINAS = tuple(ESPERADO)`, no puede dar `KeyError`. Las páginas de Firefox también están todas en `ESPERADO`.
- **Los conteos cuadran con las constantes:**
  - Chromium: 9 páginas × 2 anchos × 3 esquemas, menos los 2 recorridos de `ui-sistema` con `no-preference`, da 52.
  - Firefox: 6 páginas × 2 anchos × 2 esquemas da 24, y no salta nada porque Firefox no emula `no-preference`.
  - Coinciden con `['chromium' => 52, 'firefox' => 24]` en `tests/LineaOriginalNavegadorTest.php:179`.
- **La aserción `RECORRIDOS`** solo corre en los motores activos (`in_array(..., motoresDeBancos())`). No da falso rojo cuando se limita a un solo motor.

**Si los tests prueban el comportamiento:**
- El candado estático compara las claves exactas y en orden de las 9 páginas. También fija `ESQUEMAS` y exige que el salto sea justo la primera línea antes de `recorrer(` (regex con la indentación como referencia inversa `\1`).
- Además exige que el banco imprima `print(f"RECORRIDOS ...")`.
- En el banco real, el conteo exacto atrapa que se salte un esquema o una página de más.
- La cobertura de `ui-sistema` con `no-preference` se pierde. Es una decisión explícita y documentada (Chromium 159 emula `no-preference` como `light`; run 47281812791), no un descuido.

**`verificacion.txt` contra lo que pide el plan:**

| Verificación | Resultado registrado |
|---|---|
| Tarea 1: Pest sobre los candados | exit 0, `Tests: 4 passed (109 assertions)`, sin `(0 assertions)` |
| PHPStan | `[OK] No errors`, exit 0 |
| `red-team-fuzzer` | 0 ALTO, 0 MEDIO, exit 0 |
| `universal-pattern-detector` | exit 0; un solo hallazgo BAJO en `selector-tema.blade.php:143`, que está fuera de este diff |
| Árbol limpio y `HEAD = 3a48d67` | exit 0 |
| `final-remoto.sh` | `FINAL-REMOTO OK pr=25 head=3a48d67… run=47302946514`, exit 0 |

Todos los bloques tienen su inicio y su fin, y todo es coherente con el diff y con los SHA del plan.

**Seguridad:** no aplica. Solo cambian pruebas, el banco es sintético y no hay secretos, entradas externas ni endpoints.

**Detalle menor, no bloqueante:** en el docstring (`linea-original.py:13`), la nota «(sin preferencia no se emula: ver ESPERADO)» quedó pegada a la frase del activador explícito. Corresponde a la frase anterior sobre «Sistema». No afecta el comportamiento.

**Pendiente para dev-8e antes del merge (no lo puedo comprobar desde aquí):** el plan pide `behind_by=0` contra `develop`, los dos jobs en `pass` por nombre, y `workflow-token-sha` ya en `develop`.

VEREDICTO: APROBADO
