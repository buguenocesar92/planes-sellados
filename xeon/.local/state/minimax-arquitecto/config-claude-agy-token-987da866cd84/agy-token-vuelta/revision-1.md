Revisé el plan sellado, el diff completo y `verificacion.txt` contra el código.

**Lo que está bien**
- **Rojo y verde:** la salida `--rojo` muestra `not ok` en gt1, gt5, gt6, gt7, gt11, gt12, gt14, gt16 y gt24, como exige el plan. Después pasan los 47 tests del archivo, junto con `criticos.bats`, `shellcheck`, la suite completa (502 tests) y los dos escáneres, todos con exit 0. El diff coincide con esa evidencia: los tests nuevos están y prueban lo que dicen.
- **Alcance:** solo cambian `criticos.sh`, `critico-gemini-copia.bats` y `aislar.bash`, donde únicamente se agregó `ARQ_GEMINI_TOKEN_RECUPERAR` al `unset`.
- **Bash:** la forma `CRITICO_PY_DEVOLVER="$(cat <<'PY'` va seguida de `readonly`, y la variable se llama `cod`, no `rc`. La llamada queda entre `CRITICO_HIJO_PID=""` y `respuesta=` y se ejecuta sea cual sea el `rc`. La huella se calcula sobre la copia y los comentarios quedaron reescritos.
- **Python:** abre sin seguir enlaces (`O_NOFOLLOW`, `dir_fd`) y no se bloquea con un FIFO (`O_NONBLOCK`). Exige archivo regular con `st_nlink == 1` y pone tope de 64 KB. Cumple la condición 7 (rotación), la 8 (nadie más lo cambió) y la comprobación final antes del renombrado. Usa `os.rename` llamado por atributo, crea el temporal con `O_EXCL` y modo 600, y el `finally` lo borra si algo falla. La recuperación solo corre con el valor exacto `"1"`.
- **Seguridad:** el token nunca se imprime (gt1 lo comprueba en la salida, el log y el estado) y no vuelve ningún otro archivo (gt5). No encontré inyección, SSRF ni secretos en el código.

**Problemas**

1. `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:155-158`: si falla la apertura del token en la copia, el script siempre sale 12. Eso contradice la regla del plan (línea 59): cuando no se pudo leer nada, sale 10. El caso más común es que el token no exista en el original ni en la copia, que es justo el estado actual de la máquina de César. Entonces cada crítica de Gemini registraría `gemini token-rechazado`. La puesta en marcha del plan usa esa marca como señal de que el formato no es el esperado, así que daría un falso positivo en todas las corridas.
   - **Corrección:** separar las excepciones:
     ```python
     except FileNotFoundError:
         sys.exit(10)
     except OSError:
         sys.exit(12)
     ```
     Así se conserva el 12 que piden gt3 (enlace simbólico, ELOOP) y gt4.
   - **Test nuevo, gt32:** borrar el token original y dejar la acción vacía (`:`). Exigir `[ "$status" -eq 0 ]`, `log | grep -q 'criticar gemini ok'` y `! log | grep -q token-`.

2. `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:189-191`: el paso 6 llama a `_estado_destino(dd, True)`. Con el modo estricto, un destino que no es archivo regular, es un enlace duro o pasa de 64 KB lanza `OSError`. El `except Exception` lo convierte en 10, así que `if estado == 2: sys.exit(12)` nunca se ejecuta. El plan (línea 59) exige 12 (`token-rechazado`) para los rechazos del paso 6. Hoy los casos de gt9, gt18 y gt27 no registran nada.
   - **Corrección:** en la línea 189, cambiar a `estado, h_dst, datos_dst = _estado_destino(dd, False)` para que el código 2 llegue a `sys.exit(12)`.
   - **Tests:** agregar `log | grep -q token-rechazado` en gt9, gt18 y gt27.

VEREDICTO: CAMBIOS
