Revisé el diff (`031ab46..8e1e80a`), el log, el estado y `verificacion.txt` completo contra el plan sellado de `memos-kit-r4`. La revisión anterior era un APROBADO sin ítems pendientes, así que no hay nada marcado como [REPETIDO].

**Criterios de la Tarea 1: todos se cumplen**
- **Workflow válido:** `.github/workflows/ci.yml` ahora es YAML válido. Se volvió a sangrar el cuerpo de los dos `run: |` de composición, con el heredoc `ENVEOF` incluido.
- **Historial completo:** el checkout trae `fetch-depth: 0`.
- **Paso de instalación:** se renombró a `Instalar bats, shellcheck y age` y el `apt-get install` incluye `age python3-yaml`.
- **`Shellcheck limpio`:** usa `mapfile` y `"${files[@]}"`, sin `2>/dev/null` y sin `# shellcheck disable`.
- **`Instalar gitleaks`:** va antes de `Suite bats`. Usa `curl -fsSL` con la URL fijada de la v8.21.2, un sha256 literal, un solo `sha256sum -c` y ninguna referencia a `checksums`. Descomprime en `$RUNNER_TEMP/bin` y lo añade a `GITHUB_PATH`. La verificación local del hash dio `OK` y salida 0.
- **`Suite bats`:** corre con `pipefail` y `tee` a un archivo TAP. Detecta los skips solo en líneas TAP (`^ok [0-9]+ .* # skip`) y exige al menos un `^ok`.
- **`Buscar secretos`:** es exactamente `gitleaks detect --source . --no-banner --redact --config .gitleaks.toml`, sin Docker.
- **`.gitleaks.toml`:** solo cambió el comentario, con el texto que pide el plan.
- **`tests/ci_workflow.bats`:** no carga `ayudante.bash`, lee el workflow siempre con PyYAML y tiene los 8 casos.
  - Los 4 casos de comportamiento ejecutan el `run` real del paso con un `bats` falso. Prueban de verdad el skip, el caso verde (con los argumentos `--tap` y `tests/`), el fallo por `pipefail` y la suite vacía.
  - Hay rojo registrado antes del cambio (error de YAML, salida 1) y verde después (salida 0).
- **Commit:** tiene el mensaje literal del plan, toca solo las 3 rutas permitidas y no lleva atribución a IA. El working tree está limpio.

**Tarea final**
- La ejecución de los dos pasos de composición salió 0.
- La primera ejecución de la verificación completa salió 1: falló `not ok 61 los binds de la receta caen en la raiz del repositorio` (`tests/deploy.bats:102`). La segunda salió 0: 109 de 109 tests en `ok`, ninguno saltado. Pasaron también actionlint y shellcheck, red-team-fuzzer dio 0 hallazgos altos o medios, universal-pattern-detector solo marcó 14 de nivel BAJO y gitleaks dio `no leaks found`.
- `ci-github.sh` sobre `8e1e80a` (el HEAD): el job `pruebas` terminó en `success`.

**Seguridad y alcance:** no hay secretos reales; `DB_PASSWORD` es sintético, igual que antes. No hay `curl | sh` y el binario se verifica por hash. No se tocaron `scripts/`, `deploy/`, `sql/`, `catalogo.yaml` ni el ensayo. El Docker que se usó es solo `config`, dentro de lo que permite `## Docker permitido`.

**Dos cosas que no bloquean, para el arquitecto y para César**
- **El fallo intermitente del test 61** no lo causa este diff: `deploy.bats` no cambió. Es el mismo test que el plan ya anota como falso verde en `## Fuera de alcance`: `python3 -` sin heredoc ejecuta lo que llegue por stdin. Eso explica que su resultado dependa del entorno donde corre. Conviene subir la prioridad de ese plan aparte.
- **Falta el conteo de skips en el log del job de GitHub.** El paso `gh run view … | grep -cE 'ok [0-9]+ .* # skip'` → `0` le corresponde al arquitecto, no al constructor, y no aparece en `verificacion.txt`. Hay que registrarlo antes de cerrar el slug.

VEREDICTO: APROBADO
