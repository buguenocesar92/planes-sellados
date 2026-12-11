Revisé el plan, el diff, los commits y `verificacion.txt`. El código está bien, pero la evidencia del CI exigida por el plan sigue en rojo.

**Qué cumple**
- **El test nuevo:** `tests/Unit/DespliegueExigeEnvironmentProduccionTest.php` es idéntico al bloque `php` del plan (`plan.md:104-191`). Los tres casos cubren el comportamiento pedido y el rojo es válido: salida 3 con `SIN_ENVIRONMENT`.
- **El workflow:** `.github/workflows/desplegar.yml:204-205` agrega solo las dos líneas indicadas, entre `runs-on` y `timeout-minutes`. No cambian `if`, `permissions` ni `steps`.
- **`composer.lock`:** su diff viene solo del merge de develop (#148, `610c2ae`), ya revisado en su propio PR. El plan lo documenta en la sección «Sellado forzado», así que no lo cuento como fuera de alcance.
- **Seguridad:** no hay secretos, inyección, IDOR ni SSRF en el diff. Los dos escáneres salieron 0, y el CI sobre `610c2ae` tiene los 5 checks en verde.

**Problemas**

1. [REPETIDO] `.superpowers/minimax/fapi-ci-sin-xeon-r3/verificacion.txt:60-61` — El comando del plan (`plan.md:255`, «Antes de `revisar`» paso 3) es `bash .superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci.sh`. Su único registro terminó con `exit=1` y sin ningún mensaje, lo que apunta a que falló el `test ... -eq 3` del conteo de `✓` (`evidencia-ci.sh:15`). Los tres casos del test nuevo no quedaron demostrados con el comando sellado, y el paso 5 del plan (`plan.md:264-265`) pone ese verde como condición para cerrar.
   Para el verde se usó otro comando, `evidencia-ci-ansi-literal.sh` (`verificacion.txt:62-64`). No está en el plan y abre otro par: la compuerta empareja por texto literal, así que el par del plan sigue en rojo.
   **Corrección esperada:** que el arquitecto ajuste `evidencia-ci.sh` (por ejemplo, agregando a su `sed` de la línea 13 `-e 's/\^\[\[[0-9;]*m//g'`, si ese es de verdad el formato del log) o vuelva a sellar el plan con el nombre del script nuevo. Después hay que volver a correr el comando literal del plan con `verificar.sh … final` hasta que salga 0 con `OK: corrida <id> sobre 610c2ae…`.

2. `.superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci-ansi-literal.sh:3` — El script dice «(lo escribió el arquitecto; no se edita)», pero es una copia modificada que no figura en el plan. Esa atribución es falsa y no se puede comprobar quién lo escribió.
   **Corrección esperada:** borrar el archivo, o dejarle una cabecera que diga quién lo creó y por qué, y no usarlo como evidencia de cierre en lugar del script del plan (ver punto 1).

VEREDICTO: CAMBIOS
