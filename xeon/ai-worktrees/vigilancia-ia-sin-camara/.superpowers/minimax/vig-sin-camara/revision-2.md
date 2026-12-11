Ya revisé el plan, el diff, el log y `verificacion.txt`; ahora redacto el veredicto.

**Resultado de la revisión, ronda 2 (`vig-sin-camara`)**

**Lo que cumple el plan:**
- `scripts/levantar-stack.sh` coincide con el código del plan:
  - Lee solo `VIDEO_DEVICE` y no hace `source` del archivo.
  - Quita CRLF y comillas.
  - Si el valor está vacío, la ruta es relativa o el dispositivo no existe, va a la rama `--no-deps detector`.
  - Usa `env -u VIDEO_DEVICE` en las dos ramas y `exec`, que propaga el código de salida de `docker`.
  - Ante un argumento inválido sale con código 2.
  - La lectura del archivo de entorno va antes del `cd`.
  - No imprime valores.
- El archivo tiene modo `100755` en el diff.
- `deploy/vigilancia-ia.service` solo cambia `ExecStart=` y queda como pide el plan.
- El párrafo del README es el exacto y está en el lugar indicado.
- No cambió nada en `tests/`, `docker-compose.yml` ni `cd.sh`. No hay cambios fuera de alcance.
- `verificacion.txt` registra el rojo previo (8 fallos, 35 pasan) y después las 8 verificaciones con salida 0 (43 pasan, shellcheck 0, modo 100755, etc.). Todo esto cuadra con el diff.
- No encontré inyección, SSRF ni IDOR: el script solo usa la ruta como operando de `[[ -c ]]` y nunca la ejecuta ni la interpola en comandos.

**CAMBIOS**

1. **El CI de GitHub falla en el commit de la tarea.** `verificacion.txt:1463-1466`: `ci-github.sh` sobre `buguenocesar92/vigilancia-ia@cc1bb92` dio `failure` en el job `Pruebas · Python 3.11` (`.github/workflows/ci.yml:23-45`), con `exit=1`.
   - La reproducción local de `verificacion.txt:1467-1480` pasa, pero corre con Python 3.14 y `/usr/bin/shellcheck`, no con 3.11 y `shellcheck-py==0.11.0.1` como el CI.
   - Así que no reemplaza al CI y no explica por qué falló.
   - **Falta:** la causa del fallo, sacada del log del job 149518525715, y una corrida de `ci-github.sh` en verde sobre el commit corregido, registrada con `verificar.sh vig-sin-camara final`.
   - Si la causa es ajena a este diff (por ejemplo, el runner o `main` ya en rojo), hay que demostrarlo con el resultado del CI en `051b476` o en `main`.
   - Si el fallo viene de `scripts/levantar-stack.sh` o de la unidad, se corrige sin tocar `tests/`.

2. **Hay un secreto en texto plano en la evidencia.**
   - Dónde: `.superpowers/minimax/vig-sin-camara/verificacion.txt:28` (y se repite en cada traceback del rojo: líneas 227, 426, 633, 832, 1031…).
   - Cómo llegó: pytest volcó el `env` del subproceso, que se arma con `dict(os.environ, …)` en `tests/test_infra.py:431,478`. Ahí va el valor de `ANTHROPIC_AUTH_TOKEN`.
   - El archivo está en `.gitignore`, así que no se commiteó. Pero se reenvía a los revisores externos de la cadena, y eso cuenta como exposición.
   - **Corrección (coordinador, no el constructor):**
     - Rotar la credencial de `ANTHROPIC_AUTH_TOKEN`.
     - Desde ahora, correr el rojo con `python3 -m pytest -q --tb=line tests/test_infra.py` para que no se vuelquen los locals.
     - O, en un slug aparte (aquí los tests no se tocan), que `_levantar` y `_levantar_con` construyan un entorno mínimo (`PATH`, `HOME`) en lugar de copiar `os.environ`.
   - Como `verificacion.txt` es de solo anexar, la redacción de esas líneas la decide César.

VEREDICTO: CAMBIOS
