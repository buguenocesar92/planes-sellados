# Plan: CI del Xeon y despliegue continuo

## Diagnóstico

- El workflow ya existe y cumple el contrato principal en `.github/workflows/ci.yml:3-36`: eventos correctos, `permissions: contents: read`, runner `xeon-ci`, fallback a `ubuntu-latest`, checkout fijado, pytest, `bash -n` y build Docker.
- El CD ya está implementado en `scripts/cd-desplegar.sh:1-117`: candado, `fetch`, comprobación de rama/divergencia, consulta de CI, merge fast-forward, Compose y `/healthz`.
- Las unidades systemd ya coinciden con el contrato en `deploy/systemd/xeon-monitor-cd.service:1-8` y `deploy/systemd/xeon-monitor-cd.timer:1-9`.
- `tests/test_cicd.py:176-192` solo valida subcadenas del workflow; no parsea YAML realmente.
- `tests/test_cicd.py:50` fuerza siempre `CD_REPO`, por lo que no prueba el valor por defecto usado por systemd.
- `tests/test_cicd.py:77-81` solo comprueba que el token simulado no aparezca en avisos, no en stdout, stderr ni el log completo.
- Faltan pruebas explícitas para fallo de `fetch`, fallo de `gh`, ausencia de `sleep` después del último intento y validación de que los stubs usan operadores reales `&&` y `>>`.
- `README.md:65-86` contiene 22 líneas en la sección `CI y despliegue`; la revisión-3 marca este defecto como `[REPETIDO]`.

## Patrones de diseño (Refactoring Guru)

**No.** La solución es configuración declarativa más un script shell lineal con salidas tempranas; introducir un patrón añadiría indirección sin beneficio.

## Cambios al plan

No se cambian los criterios de aceptación funcionales. Se conservan las tareas de CI y CD ya cumplidas, se refuerzan sus pruebas según la crítica anterior y se reescribe la corrección repetida del README con pasos concretos. No se añade validación de la URL remota de `origin`, porque no forma parte del contrato aprobado y ampliaría el alcance.

## Tarea 1: Conservar y blindar el workflow de CI

Estado actual: cumplida en `.github/workflows/ci.yml:3-36`. No reescribir el workflow salvo que alguna línea difiera de estos contratos exactos:

```yaml
permissions:
  contents: read

runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
```

Debe conservar:

- `workflow_dispatch`, `push` y `pull_request` sobre `main`.
- `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1`.
- Instalación en `.venv`.
- `PYTHONDONTWRITEBYTECODE=1 .venv/bin/python -m pytest -q -p no:cacheprovider`.
- `bash -n scripts/cd-desplegar.sh`.
- `docker build -q -t xeon-monitor-ci .`.
- Ningún `secrets.` ni `pull_request_target`.
- Los operadores deben ser literales `&&`; no escribir `&amp;&amp;`.

Archivos:

- Conservar `.github/workflows/ci.yml`.
- Modificar `tests/test_cicd.py`.
- Modificar `requirements-dev.txt` y añadir exactamente `PyYAML==6.0.2`.

Test TDD completo para reemplazar `test_workflow_ci`:

```python
def test_workflow_ci():
    import yaml

    ruta = RAIZ / ".github" / "workflows" / "ci.yml"
    raw = ruta.read_text()
    parsed = yaml.safe_load(raw)

    assert isinstance(parsed, dict)
    assert isinstance(parsed["jobs"]["pruebas"], dict)
    assert "workflow_dispatch:" in raw
    assert "push:\n    branches: [main]" in raw
    assert "pull_request:\n    branches: [main]" in raw
    assert "permissions:\n  contents: read" in raw
    assert "vars.RUNNER_CI == 'xeon'" in raw
    assert 'fromJSON(\'["self-hosted","xeon-ci"]\')' in raw
    assert "github.event.pull_request.head.repo.full_name == github.repository" in raw
    assert "actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1" in raw
    assert "python3 -m venv .venv" in raw
    assert ".venv/bin/python -m pytest" in raw
    assert "bash -n scripts/cd-desplegar.sh" in raw
    assert "docker build" in raw
    assert "secrets." not in raw
    assert "pull_request_target" not in raw
    assert "&amp;" not in raw
    assert "&gt;" not in raw
```

Verificación exacta:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -q -p no:cacheprovider tests/test_cicd.py -k test_workflow_ci
```

Salida esperada:

```text
1 passed
```

Criterios de aceptación:

- El YAML se puede cargar con `yaml.safe_load`.
- La expresión `runs-on` contiene `&&` real y no entidades HTML.
- El test pasa sin conectarse a GitHub ni a un runner Xeon.

## Tarea 2: Conservar el CD y completar sus pruebas de contrato

Estado actual: cumplida en `scripts/cd-desplegar.sh:13-117` y en las unidades systemd. No cambiar la lógica salvo que deje de coincidir con estos fragmentos exactos:

```bash
tok=$(gh auth token --user "$CD_GH_CUENTA") || exit 1
ci=$(GH_TOKEN="$tok" gh api "repos/$CD_GH_REPO/commits/$remoto/check-runs" --jq \
    '.check_runs | map(.conclusion) | if length == 0 then "pendiente" elif any(. == null or . == "cancelled") then "pendiente" elif all(. == "success" or . == "skipped") then "verde" else "rojo" end') || exit 1
```

```bash
if ((intento < CD_INTENTOS)); then
    sleep "$CD_ESPERA"
fi
```

```bash
docker compose -f "$CD_REPO/docker-compose.yml" --project-directory "$CD_REPO" up -d --build
```

Archivos:

- Conservar `scripts/cd-desplegar.sh`.
- Conservar `deploy/systemd/xeon-monitor-cd.service`.
- Conservar `deploy/systemd/xeon-monitor-cd.timer`.
- Modificar `tests/test_cicd.py`.

Cambios obligatorios en la fixture `cd`:

1. Eliminar `"CD_REPO": str(RAIZ)` del diccionario `env`; así se prueba el valor por defecto calculado desde `BASH_SOURCE`.
2. Añadir stubs configurables para `fetch`, `gh auth`, `gh api` y `sleep`.
3. Registrar el token simulado en el objeto de fixture mediante un valor generado en el test; no imprimirlo en el plan ni en avisos.
4. En todos los stubs, usar `>>` real, nunca `&gt;&gt;`.

Añadir estos tests completos:

```python
def test_fetch_falla_sin_aviso(cd):
    cd.cfg["FETCH"] = "1"
    r, log = cd.correr()

    assert r.returncode == 1
    assert _avisos(log) == []
    assert "gh api" not in log
    assert "docker compose" not in log
```

```python
@pytest.mark.parametrize("campo", ["GH_AUTH", "GH_API"])
def test_gh_falla_sin_aviso(cd, campo):
    cd.cfg[campo] = "1"
    r, log = cd.correr()

    assert r.returncode == 1
    assert _avisos(log) == []
    assert "docker compose" not in log
```

Reemplazar `test_consulta_ci_con_la_cuenta_personal` por:

```python
def test_consulta_ci_con_la_cuenta_personal(cd):
    r, log = cd.correr()

    assert r.returncode == 0
    assert "gh auth token --user buguenocesar92" in log
    assert f"gh api repos/buguenocesar92/xeon-monitor/commits/{B}/check-runs" in log

    for salida in (log, r.stdout, r.stderr):
        assert cd.token not in salida
```

Añadir:

```python
def test_no_duerme_despues_del_ultimo_intento(cd):
    cd.cfg["CURL"] = "22"
    r, log = cd.correr()

    assert r.returncode == 1
    assert sum(line.startswith("curl ") for line in log.splitlines()) == 2
    assert sum(line.startswith("sleep ") for line in log.splitlines()) == 1
```

Modificar `test_despliega_si_ci_verde` para comprobar también:

```python
assert f"git -C {RAIZ} fetch -q origin main" in log
assert f"docker compose -f {RAIZ}/docker-compose.yml --project-directory {RAIZ} up -d --build" in log
```

La suite existente debe conservar sus pruebas de candado, divergencia, rama, CI pendiente/rojo, Compose, salud, merge y systemd.

Verificación exacta:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -q -p no:cacheprovider tests/test_cicd.py
```

Salida esperada antes de la Tarea 3:

```text
21 passed
```

Verificación de shell:

```bash
command -v shellcheck >/dev/null || { echo "shellcheck requerido" >&2; exit 1; }
shellcheck scripts/cd-desplegar.sh
```

Salida esperada: código `0` y ninguna observación.

Criterios de aceptación:

- La fixture ejecuta el script sin definir `CD_REPO`.
- Un fallo de `fetch`, `gh auth token` o `gh api` termina con código `1` y sin aviso.
- El token simulado no aparece en log, stdout ni stderr.
- Con dos fallos de salud se ejecuta exactamente un `sleep`.
- Los avisos contienen únicamente estado y SHA corto.
- Las unidades systemd permanecen sin cambios funcionales.

## Tarea 3: Corregir la sección repetidamente rechazada del README

Archivos:

- Modificar únicamente `README.md`.
- Modificar `tests/test_cicd.py` para añadir el test antes de editar el README.

TDD, paso a paso:

1. Añadir el test siguiente y ejecutarlo; debe fallar con la sección actual de 20 líneas de contenido.
2. Reemplazar desde `## CI y despliegue` hasta el final por el bloque exacto indicado.
3. Ejecutar de nuevo el test; debe pasar.
4. Ejecutar la suite completa.

Test completo:

```python
def test_readme_ci_y_despliegue_cabe_en_diez_lineas():
    raw = (RAIZ / "README.md").read_text()
    contenido = raw.split("## CI y despliegue\n", 1)[1]
    contenido = contenido.split("\n## ", 1)[0].strip("\n")
    lineas = contenido.splitlines()

    assert 5 <= len(lineas) <= 10
    assert "buguenocesar92" in contenido
    assert "xeon-ci" in contenido
    assert "ubuntu-latest" in contenido
    assert "pytest" in contenido
    assert "despliega solo commits en verde" in contenido
    assert "cp deploy/systemd/* ~/.config/systemd/user/ && systemctl --user daemon-reload && systemctl --user enable --now xeon-monitor-cd.timer" in contenido
    assert "systemctl --user stop xeon-monitor-cd.timer" in contenido
    assert "$CD_ESTADO/desplegado" in contenido
```

Contenido exacto esperado:

```markdown
## CI y despliegue
El CI corre en las VMs efímeras del Xeon, en la instancia personal `buguenocesar92` (`xeon-ci`); los pull requests de forks usan `ubuntu-latest`.
Cada push a `main` ejecuta pytest y construye la imagen Docker; el host consulta ese CI y despliega solo commits en verde, verificando `/healthz`.
Instala y activa las unidades:
`cp deploy/systemd/* ~/.config/systemd/user/ && systemctl --user daemon-reload && systemctl --user enable --now xeon-monitor-cd.timer`
Pausa el timer con: `systemctl --user stop xeon-monitor-cd.timer`.
`$CD_ESTADO/desplegado` (por defecto `~/.local/state/xeon-monitor-cd`) guarda el SHA del último commit desplegado.
```

Verificación exacta:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -q -p no:cacheprovider tests/test_cicd.py -k test_readme_ci_y_despliegue_cabe_en_diez_lineas
```

Salida esperada:

```text
1 passed
```

Verificación final:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -q -p no:cacheprovider tests
shellcheck scripts/cd-desplegar.sh
bash -n scripts/cd-desplegar.sh
```

Salida esperada: código `0`, `0 failed` y `22 passed` en `tests/test_cicd.py`.

Criterios de aceptación:

- La sección tiene entre 5 y 10 líneas de contenido.
- Conserva CI Xeon, fallback de forks, despliegue únicamente en verde, instalación, pausa y ubicación del SHA.
- No se modifica ninguna otra sección del README.

## Fuera de alcance

- No tocar `app/`, `docker-compose.yml`, `Dockerfile` ni `scripts/generar-env.sh`.
- No tocar archivos `.env`, certificados, llaves, `auth.json`, archivos `sops` ni credenciales.
- No crear el repositorio remoto ni hacer `push`.
- No configurar `RUNNER_CI`, `CI_REPOS` ni reiniciar el despachador externo.
- No instalar ni activar las unidades systemd en el host.
- No añadir validación de la URL de `origin`.
- No borrar ni modificar los artefactos de `.superpowers/minimax/`.
- No reemplazar pruebas de hardware; solo monkeypatchearlas si una ejecución real demuestra que dependen de sensores.

PLAN_LISTO
# Plan: CI del Xeon y despliegue continuo

## Diagnóstico

- El workflow ya existe y cumple el contrato principal en `.github/workflows/ci.yml:3-36`: eventos correctos, `permissions: contents: read`, runner `xeon-ci`, fallback a `ubuntu-latest`, checkout fijado, pytest, `bash -n` y build Docker.
- El CD ya está implementado en `scripts/cd-desplegar.sh:1-117`: candado, `fetch`, comprobación de rama/divergencia, consulta de CI, merge fast-forward, Compose y `/healthz`.
- Las unidades systemd ya coinciden con el contrato en `deploy/systemd/xeon-monitor-cd.service:1-8` y `deploy/systemd/xeon-monitor-cd.timer:1-9`.
- `tests/test_cicd.py:176-192` solo valida subcadenas del workflow; no parsea YAML realmente.
- `tests/test_cicd.py:50` fuerza siempre `CD_REPO`, por lo que no prueba el valor por defecto usado por systemd.
- `tests/test_cicd.py:77-81` solo comprueba que el token simulado no aparezca en avisos, no en stdout, stderr ni el log completo.
- Faltan pruebas explícitas para fallo de `fetch`, fallo de `gh`, ausencia de `sleep` después del último intento y validación de que los stubs usan operadores reales `&&` y `>>`.
- `README.md:65-86` contiene 22 líneas en la sección `CI y despliegue`; la revisión-3 marca este defecto como `[REPETIDO]`.

## Patrones de diseño (Refactoring Guru)

**No.** La solución es configuración declarativa más un script shell lineal con salidas tempranas; introducir un patrón añadiría indirección sin beneficio.

## Cambios al plan

No se cambian los criterios de aceptación funcionales. Se conservan las tareas de CI y CD ya cumplidas, se refuerzan sus pruebas según la crítica anterior y se reescribe la corrección repetida del README con pasos concretos. No se añade validación de la URL remota de `origin`, porque no forma parte del contrato aprobado y ampliaría el alcance.

## Tarea 1: Conservar y blindar el workflow de CI

Estado actual: cumplida en `.github/workflows/ci.yml:3-36`. No reescribir el workflow salvo que alguna línea difiera de estos contratos exactos:

```yaml
permissions:
  contents: read

runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
```

Debe conservar:

- `workflow_dispatch`, `push` y `pull_request` sobre `main`.
- `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1`.
- Instalación en `.venv`.
- `PYTHONDONTWRITEBYTECODE=1 .venv/bin/python -m pytest -q -p no:cacheprovider`.
- `bash -n scripts/cd-desplegar.sh`.
- `docker build -q -t xeon-monitor-ci .`.
- Ningún `secrets.` ni `pull_request_target`.
- Los operadores deben ser literales `&&`; no escribir `&amp;&amp;`.

Archivos:

- Conservar `.github/workflows/ci.yml`.
- Modificar `tests/test_cicd.py`.
- Modificar `requirements-dev.txt` y añadir exactamente `PyYAML==6.0.2`.

Test TDD completo para reemplazar `test_workflow_ci`:

```python
def test_workflow_ci():
    import yaml

    ruta = RAIZ / ".github" / "workflows" / "ci.yml"
    raw = ruta.read_text()
    parsed = yaml.safe_load(raw)

    assert isinstance(parsed, dict)
    assert isinstance(parsed["jobs"]["pruebas"], dict)
    assert "workflow_dispatch:" in raw
    assert "push:\n    branches: [main]" in raw
    assert "pull_request:\n    branches: [main]" in raw
    assert "permissions:\n  contents: read" in raw
    assert "vars.RUNNER_CI == 'xeon'" in raw
    assert 'fromJSON(\'["self-hosted","xeon-ci"]\')' in raw
    assert "github.event.pull_request.head.repo.full_name == github.repository" in raw
    assert "actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1" in raw
    assert "python3 -m venv .venv" in raw
    assert ".venv/bin/python -m pytest" in raw
    assert "bash -n scripts/cd-desplegar.sh" in raw
    assert "docker build" in raw
    assert "secrets." not in raw
    assert "pull_request_target" not in raw
    assert "&amp;" not in raw
    assert "&gt;" not in raw
```

Verificación exacta:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -q -p no:cacheprovider tests/test_cicd.py -k test_workflow_ci
```

Salida esperada:

```text
1 passed
```

Criterios de aceptación:

- El YAML se puede cargar con `yaml.safe_load`.
- La expresión `runs-on` contiene `&&` real y no entidades HTML.
- El test pasa sin conectarse a GitHub ni a un runner Xeon.

## Tarea 2: Conservar el CD y completar sus pruebas de contrato

Estado actual: cumplida en `scripts/cd-desplegar.sh:13-117` y en las unidades systemd. No cambiar la lógica salvo que deje de coincidir con estos fragmentos exactos:

```bash
tok=$(gh auth token --user "$CD_GH_CUENTA") || exit 1
ci=$(GH_TOKEN="$tok" gh api "repos/$CD_GH_REPO/commits/$remoto/check-runs" --jq \
    '.check_runs | map(.conclusion) | if length == 0 then "pendiente" elif any(. == null or . == "cancelled") then "pendiente" elif all(. == "success" or . == "skipped") then "verde" else "rojo" end') || exit 1
```

```bash
if ((intento < CD_INTENTOS)); then
    sleep "$CD_ESPERA"
fi
```

```bash
docker compose -f "$CD_REPO/docker-compose.yml" --project-directory "$CD_REPO" up -d --build
```

Archivos:

- Conservar `scripts/cd-desplegar.sh`.
- Conservar `deploy/systemd/xeon-monitor-cd.service`.
- Conservar `deploy/systemd/xeon-monitor-cd.timer`.
- Modificar `tests/test_cicd.py`.

Cambios obligatorios en la fixture `cd`:

1. Eliminar `"CD_REPO": str(RAIZ)` del diccionario `env`; así se prueba el valor por defecto calculado desde `BASH_SOURCE`.
2. Añadir stubs configurables para `fetch`, `gh auth`, `gh api` y `sleep`.
3. Registrar el token simulado en el objeto de fixture mediante un valor generado en el test; no imprimirlo en el plan ni en avisos.
4. En todos los stubs, usar `>>` real, nunca `&gt;&gt;`.

Añadir estos tests completos:

```python
def test_fetch_falla_sin_aviso(cd):
    cd.cfg["FETCH"] = "1"
    r, log = cd.correr()

    assert r.returncode == 1
    assert _avisos(log) == []
    assert "gh api" not in log
    assert "docker compose" not in log
```

```python
@pytest.mark.parametrize("campo", ["GH_AUTH", "GH_API"])
def test_gh_falla_sin_aviso(cd, campo):
    cd.cfg[campo] = "1"
    r, log = cd.correr()

    assert r.returncode == 1
    assert _avisos(log) == []
    assert "docker compose" not in log
```

Reemplazar `test_consulta_ci_con_la_cuenta_personal` por:

```python
def test_consulta_ci_con_la_cuenta_personal(cd):
    r, log = cd.correr()

    assert r.returncode == 0
    assert "gh auth token --user buguenocesar92" in log
    assert f"gh api repos/buguenocesar92/xeon-monitor/commits/{B}/check-runs" in log

    for salida in (log, r.stdout, r.stderr):
        assert cd.token not in salida
```

Añadir:

```python
def test_no_duerme_despues_del_ultimo_intento(cd):
    cd.cfg["CURL"] = "22"
    r, log = cd.correr()

    assert r.returncode == 1
    assert sum(line.startswith("curl ") for line in log.splitlines()) == 2
    assert sum(line.startswith("sleep ") for line in log.splitlines()) == 1
```

Modificar `test_despliega_si_ci_verde` para comprobar también:

```python
assert f"git -C {RAIZ} fetch -q origin main" in log
assert f"docker compose -f {RAIZ}/docker-compose.yml --project-directory {RAIZ} up -d --build" in log
```

La suite existente debe conservar sus pruebas de candado, divergencia, rama, CI pendiente/rojo, Compose, salud, merge y systemd.

Verificación exacta:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -q -p no:cacheprovider tests/test_cicd.py
```

Salida esperada antes de la Tarea 3:

```text
21 passed
```

Verificación de shell:

```bash
command -v shellcheck >/dev/null || { echo "shellcheck requerido" >&2; exit 1; }
shellcheck scripts/cd-desplegar.sh
```

Salida esperada: código `0` y ninguna observación.

Criterios de aceptación:

- La fixture ejecuta el script sin definir `CD_REPO`.
- Un fallo de `fetch`, `gh auth token` o `gh api` termina con código `1` y sin aviso.
- El token simulado no aparece en log, stdout ni stderr.
- Con dos fallos de salud se ejecuta exactamente un `sleep`.
- Los avisos contienen únicamente estado y SHA corto.
- Las unidades systemd permanecen sin cambios funcionales.

## Tarea 3: Corregir la sección repetidamente rechazada del README

Archivos:

- Modificar únicamente `README.md`.
- Modificar `tests/test_cicd.py` para añadir el test antes de editar el README.

TDD, paso a paso:

1. Añadir el test siguiente y ejecutarlo; debe fallar con la sección actual de 20 líneas de contenido.
2. Reemplazar desde `## CI y despliegue` hasta el final por el bloque exacto indicado.
3. Ejecutar de nuevo el test; debe pasar.
4. Ejecutar la suite completa.

Test completo:

```python
def test_readme_ci_y_despliegue_cabe_en_diez_lineas():
    raw = (RAIZ / "README.md").read_text()
    contenido = raw.split("## CI y despliegue\n", 1)[1]
    contenido = contenido.split("\n## ", 1)[0].strip("\n")
    lineas = contenido.splitlines()

    assert 5 <= len(lineas) <= 10
    assert "buguenocesar92" in contenido
    assert "xeon-ci" in contenido
    assert "ubuntu-latest" in contenido
    assert "pytest" in contenido
    assert "despliega solo commits en verde" in contenido
    assert "cp deploy/systemd/* ~/.config/systemd/user/ && systemctl --user daemon-reload && systemctl --user enable --now xeon-monitor-cd.timer" in contenido
    assert "systemctl --user stop xeon-monitor-cd.timer" in contenido
    assert "$CD_ESTADO/desplegado" in contenido
```

Contenido exacto esperado:

```markdown
## CI y despliegue
El CI corre en las VMs efímeras del Xeon, en la instancia personal `buguenocesar92` (`xeon-ci`); los pull requests de forks usan `ubuntu-latest`.
Cada push a `main` ejecuta pytest y construye la imagen Docker; el host consulta ese CI y despliega solo commits en verde, verificando `/healthz`.
Instala y activa las unidades:
`cp deploy/systemd/* ~/.config/systemd/user/ && systemctl --user daemon-reload && systemctl --user enable --now xeon-monitor-cd.timer`
Pausa el timer con: `systemctl --user stop xeon-monitor-cd.timer`.
`$CD_ESTADO/desplegado` (por defecto `~/.local/state/xeon-monitor-cd`) guarda el SHA del último commit desplegado.
```

Verificación exacta:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -q -p no:cacheprovider tests/test_cicd.py -k test_readme_ci_y_despliegue_cabe_en_diez_lineas
```

Salida esperada:

```text
1 passed
```

Verificación final:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -q -p no:cacheprovider tests
shellcheck scripts/cd-desplegar.sh
bash -n scripts/cd-desplegar.sh
```

Salida esperada: código `0`, `0 failed` y `22 passed` en `tests/test_cicd.py`.

Criterios de aceptación:

- La sección tiene entre 5 y 10 líneas de contenido.
- Conserva CI Xeon, fallback de forks, despliegue únicamente en verde, instalación, pausa y ubicación del SHA.
- No se modifica ninguna otra sección del README.

## Fuera de alcance

- No tocar `app/`, `docker-compose.yml`, `Dockerfile` ni `scripts/generar-env.sh`.
- No tocar archivos `.env`, certificados, llaves, `auth.json`, archivos `sops` ni credenciales.
- No crear el repositorio remoto ni hacer `push`.
- No configurar `RUNNER_CI`, `CI_REPOS` ni reiniciar el despachador externo.
- No instalar ni activar las unidades systemd en el host.
- No añadir validación de la URL de `origin`.
- No borrar ni modificar los artefactos de `.superpowers/minimax/`.
- No reemplazar pruebas de hardware; solo monkeypatchearlas si una ejecución real demuestra que dependen de sensores.

PLAN_LISTO
