Revisé el diff contra el plan y contrasté `verificacion.txt` con el código y los tests. No encontré nada que haya que corregir.

**Tarea 1 (rutas relativas de semgrep): cumple.**
- `universal-pattern-detector:1713` es exactamente el cambio del plan: `p = _ruta_semgrep(str(r.get("path", "")), raiz)`.
- `SEMGREP_FALSO` se amplió tal como pide el plan (`tests/test_detectores_fallos_silenciosos.py:255-260`).
- El test (`:377-384`) es el del plan con un solo ajuste, `_correr(codigos=(0, 1))`. Está justificado: el hallazgo de severidad ERROR hace que el detector salga con exit 1, y la aserción sobre `archivo` quedó intacta. `_correr` acepta ese parámetro (`:345-347`).
- El rojo registrado coincide con lo que predice el plan: `archivo` salió como `<REPO>/app/ok.py`. Eso confirma que el detector corre con cwd=REPO y que el test prueba el bug de verdad.

**Tarea 2 (descartada): cumple.**
- Se entregó solo el test CLI de regresión (`:203-214`). Comprueba que en los tres casos se declare un directorio que termina en `café` y que ninguna ruta lleve `\303` ni comillas.
- No hay `_desescapar_ruta_git` ni `core.quotepath` en el código.
- La sección "T2 rojo" de `verificacion.txt` (líneas 99-160) corresponde a tests del enfoque descartado, que ya no existen en el árbol. Es historial acumulado con `tee -a`, no código entregado. No bloquea, pero puede confundir a quien lea la evidencia.

**Tarea 3 (deduplicar `_no_analizado`): cumple.**
- `clave = os.path.abspath(str(ruta))` está igual en ambos detectores (`universal-pattern-detector:948` y `pattern-detector.py:876`).
- El test es literal al del plan. El rojo registrado coincide con las tres entradas que el plan espera.
- `test_no_analizado_agrupa_por_archivo_en_ambos` sigue en verde.

**Tarea 4 (verificación global): cumple.**
- La suite pasa entera: 293 tests OK, 1 omitido.
- red-team-fuzzer reporta 8 ALTO, todos en `strix-guard/tests/*.bats`. Son anteriores a este trabajo y quedan fuera de los archivos tocados.
- El detector, corrido con `--with-semgrep --base 435083e`, no muestra ningún `no_analizado` con rutas citadas ni duplicadas.

**Desviación documentada, aceptable.** Los comandos de verificación del plan (`python3 -m unittest tests.test_detectores_fallos_silenciosos...`) fallan con `ImportError` por cómo se importan los tests. MiniMax lo dejó anotado y usó `discover -s tests -k` en su lugar, lo que da una cobertura equivalente.

**Alcance y seguridad.** El diff solo toca `universal-pattern-detector`, `pattern-detector.py`, `tests/test_detectores_fallos_silenciosos.py` y `verificacion.txt`. Los commits son uno por tarea, con los mensajes del plan. No hay cambios fuera de alcance, ni en `api-exports`, ni secretos, ni vectores de inyección nuevos.

VEREDICTO: APROBADO
