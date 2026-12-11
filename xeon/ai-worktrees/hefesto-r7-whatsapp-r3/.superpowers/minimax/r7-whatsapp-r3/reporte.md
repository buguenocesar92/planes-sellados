# Reporte del constructor: r7-whatsapp-r3

## Commits (locales, sin push)

| Tarea | sha | asunto |
|---|---|---|
| 1 test | `7aab5696` | test(whatsapp): el seudónimo usa PSEUDONIMO_KEY y nunca APP_KEY |
| 1 fix | `a98b935c` | fix(whatsapp): el seudónimo usa la clave propia PSEUDONIMO_KEY |
| 2 test | `bbe7d4c3` | test(whatsapp): los consentimientos revocados se purgan a los 5 años |
| 2 fix | `1fd26103` | fix(whatsapp): purga de los consentimientos revocados a los 5 años |

`test/r7-whatsapp-r3-rojo`: **no creada**. Ver `bloqueo.md`: el plan saca el test de `feature/r7-whatsapp-spec`,
que sigue en `2b7d3640` y no tiene el archivo.

## Evidencia en verificacion.txt

- Tarea 1: rojo `exit=1` (15 failed, con las razones esperadas) y tres verdes `exit=0`.
- Tarea 2: rojo `exit=1` (2 failed, con las razones esperadas) y tres verdes `exit=0`.
- Tarea 3: sin evidencia (bloqueada).
- Final: Pest 83 passed, red-team-fuzzer 0 ALTO / 0 MEDIO, universal-pattern-detector salida 0. Se corrió antes de
  la Tarea 3 porque no depende de ella; si el arquitecto quiere el orden estricto, se repite tras desbloquear.

## Notas

- `comprobar-tdd.sh` imprime avisos `comm: la entrada no está en orden ordenado` (locale de `sort` vs `comm`), pero
  termina en `TDD_OK` con `exit=0`. No se editó el script.
- El primer intento del commit 2.3 lo frenó el pre-commit (PHPStan) porque al copiar el comando desde el plan se coló
  la línea de la valla ```` ```php ````. Se quitó esa línea (el archivo queda idéntico al bloque del plan, comprobado
  con `diff`) y el commit pasó. No se usó `--no-verify`.
- `universal-pattern-detector` informa un BAJO en `app/WhatsApp/WhatsAppNotifier.php:135` (`crear` con 7
  parámetros): es código de r2, no tocado aquí; el plan decidió que no amerita patrón.
- No se corrieron tests con base (`PurgeWhatsAppConsentsTest`, `SuperficiesDelNegocioTest`, `ArranqueDeProduccionTest`):
  el plan los deja al CI.
