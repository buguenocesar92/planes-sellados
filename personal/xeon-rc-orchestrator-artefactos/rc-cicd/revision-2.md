## Revisión rc-cicd, ronda 2 de 4

La revisión de la ronda 1 no dejó ítems abiertos, así que no hay correcciones pendientes ni [REPETIDO].

### Cumplimiento del plan, contrastado con el diff

- **Tarea 1: workflow de CI** (`.github/workflows/ci.yml`)
  - Los disparadores, `permissions: contents: read`, `concurrency` y la expresión `runs-on` coinciden con el plan, y `runs-on` está copiada literal.
  - Las dos acciones van fijadas al SHA del plan, con `persist-credentials: false`.
  - Están `timeout-minutes: 20`, Python 3.12 y `uv==0.13.5`.
  - Sin sudo, el paso de herramientas emite `::warning::` y sigue.
  - Corre `uv sync --frozen`, pytest con `-p no:cacheprovider`, ruff y el paso «Shell».
  - Lleva la cabecera en español que pide el plan.
  - No usa `secrets.`, `ssh` ni `systemctl`.
  - `tests/test_ci_workflow.py` es idéntico al plan.
- **Tarea 2: script de CD** (`scripts/cd-desplegar.sh`)
  - Variables, valores por defecto y orden de pasos según el plan:
    - candado, que sale con 0 si está ocupado;
    - fetch, que sale con 1 sin aviso si falla;
    - «al día»;
    - pospone si hay cambios en archivos versionados o si la copia no está en main;
    - si main diverge, avisa una vez y sale con 1;
    - CI en rojo: avisa una vez y sale con 0; pendiente: sale con 0;
    - avance fast-forward y luego `install.sh`;
    - chequeo de salud solo si el bot está habilitado;
    - marca el commit y avisa.
  - Los avisos llevan solo el estado y `$corto`.
  - El token solo viaja en `GH_TOKEN` hacia `gh` y nunca se imprime.
  - `$remoto` sale de `rev-parse`, así que es hex y no hay inyección en los nombres de archivo.
  - `tests/test_cd.py` es equivalente al plan: solo cambian saltos de línea, y el fake `sctl` genera el mismo script.
- **Tarea 3: timer e instalación**
  - La unidad `.service.in` y el `.timer` tienen exactamente lo pedido.
  - `install.sh` renderiza la unidad de CD después de la misma guardia de caracteres (`install.sh:60-64`, que valida el mismo `$REPO`).
  - Copia el timer con modo 644 y lo habilita siempre después de `daemon-reload`.
  - `tests/test_install.py` acota la aserción al servicio del bot, como pide el plan, y comprueba que existen las dos unidades.
  - `tests/test_cd_units.py` es idéntico al plan.
- **Tarea 4: README**
  - La sección «CI/CD» cubre los seis puntos del plan.

### Criterios de aceptación

- **TDD:** `verificacion.txt` muestra para cada tarea un rojo coherente (los archivos todavía no existían) y después el verde. En la verificación final: 283 tests pasan, ruff limpio, shellcheck y `bash -n` con salida 0, y los dos escáneres sin hallazgos.
- **Aislamiento:** los tests usan `tmp_path`, un repositorio bare local y fakes para gh, systemctl, avisar e instalar. No tocan el HOME, systemd, GitHub ni un git remoto reales.
- **Commits:** hay uno por tarea, en español y sin atribución a IA. No hay push.
- **Alcance:** no se tocó nada de `src/` ni fuera de las rutas permitidas.

### Observaciones (no bloquean; son defectos del plan, no de MiniMax)

1. **`bash -n install.sh scripts/*.sh termux/*.sh`** (`ci.yml:79`, y la misma línea en la verificación final): `bash -n` revisa solo el primer archivo y toma los demás como argumentos. En la práctica solo se valida la sintaxis de `install.sh`. Lo cubre `shellcheck` cuando está instalado. Para corregirlo en un plan posterior: `for f in install.sh scripts/*.sh termux/*.sh; do bash -n "$f"; done`, y ajustar el string que exige `test_ci_workflow.py`.
2. **`ci.yml:63`:** `apt-get install` corre sin `apt-get update` previo. En una VM recién creada, con listas de paquetes viejas, puede fallar y dejar el CI en rojo por un problema de infraestructura.
3. **Candado `mkdir`** (`cd-desplegar.sh:593`): vive en `~/.local/state`. Si se corta la luz a mitad de una corrida, el candado queda puesto y el CD responde «ocupado» para siempre, sin avisar a nadie. Convendría tratar el candado como vencido según su antigüedad, o moverlo a `$XDG_RUNTIME_DIR`.
4. **`universal-pattern-detector`** reportó «0 archivos analizados». No falló, pero tampoco revisó nada del diff.

VEREDICTO: APROBADO
