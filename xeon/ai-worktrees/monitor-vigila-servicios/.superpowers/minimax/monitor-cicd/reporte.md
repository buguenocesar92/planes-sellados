# monitor-cicd — CI en las VMs del Xeon y despliegue continuo

Implementación completa del plan `.superpowers/minimax/monitor-cicd/plan.md`, tarea por
tarea, en la rama `main` de `/home/cesar/xeon-monitor`. No hay bloqueos: `bloqueo.md` no
se creó.

## Qué quedó hecho

### Tarea 1 — Workflow de CI (`6db0b13`)

- `.github/workflows/ci.yml`: job `pruebas` que corre en el runner self-hosted
  `xeon-ci` cuando el repo define `RUNNER_CI=xeon`, y en `ubuntu-latest` en cualquier
  otro caso. Los pull requests desde forks nunca llegan al Xeon. `permissions:
  contents: read`, `actions/checkout` clavado al SHA `3d3c42e5aac5ba805825da76410c181273ba90b1`,
  sin `secrets.` y sin `pull_request_target`. No hay ninguna expresión `${{ }}` dentro de
  un paso `run:`, así que no hay entrada no confiable interpolada en el shell.
- `tests/test_cicd.py`: copia literal del bloque del plan (verificado con `diff` contra el
  propio plan: idéntico).

**Cláusula de tests dependientes del hardware: no aplicó.** La suite completa ya pasaba
dentro de `python:3.11-slim` (contenedor sin sensores, sin `/sys/class/thermal` y sin
Docker del host), así que no hubo que tocar ningún test existente. Queda registrado en el
commit de la tarea.

### Tarea 2 — Despliegue continuo en el host (`e90bac6`)

- `scripts/cd-desplegar.sh` (ejecutable, `set -euo pipefail`, `shellcheck` limpio): los
  diez pasos del contrato en el orden exacto, con candado por `mkdir`, `trap` que lo
  libera sólo si el script lo tomó, y un único aviso por commit remoto en los casos de
  CI rojo y de main divergente. Los avisos llevan sólo estado y SHA corto; el token se
  captura en una variable y nunca se imprime ni se exporta.
- `deploy/systemd/xeon-monitor-cd.service` y `deploy/systemd/xeon-monitor-cd.timer`.
- `README.md`: sección «CI y despliegue».

## Verificaciones (`.superpowers/minimax/monitor-cicd/verificacion.txt`)

| Tarea | Comando | Exit |
|---|---|---|
| 1 (rojo) | `PYTEST tests/test_cicd.py -k workflow` | 1 — falla por `FileNotFoundError` del workflow |
| 1 | `PYTEST tests/test_cicd.py -k workflow` | 0 |
| 2 (rojo) | `PYTEST tests/test_cicd.py` | 1 — 15 fallos por el script inexistente |
| 2 | `PYTEST tests/test_cicd.py` | 0 — 17 pasan |
| 2 | `shellcheck scripts/cd-desplegar.sh` | 0 |
| final | `PYTEST tests` | 0 — 95 pasan |
| final | `shellcheck scripts/cd-desplegar.sh` | 0 |
| final | `red-team-fuzzer .` | 0 — 0 hallazgos |
| final | `universal-pattern-detector --with-semgrep .` | 0 — 0 hallazgos |
| final | `red-team-fuzzer --base 88e037b .` | 0 — 16 archivos, 0 hallazgos (diff completo del plan) |
| final | `universal-pattern-detector --base 88e037b --with-semgrep .` | 0 — 0 hallazgos |

El registro también conserva un intento fallido de la Tarea 1 (`exit=1`): la primera
versión del workflow traía mal copiado el SHA de `actions/checkout` (37 caracteres en vez
de 40) y el test lo detectó; se corrigió y volvió a verde.

### Prueba de humo en el host

`bash scripts/cd-desplegar.sh` con el repo real (que todavía no tiene remoto) falla el
`fetch`, escribe el motivo por stderr, sale con 1, **no** avisa a Telegram y libera el
candado. Es el comportamiento que pide el contrato para un corte de red.

## Riesgos que quedan anotados (no son bloqueos)

1. **Runner self-hosted y pull requests.** La expresión de `runs-on` manda al runner
   `xeon-ci` los pull requests abiertas desde ramas **del mismo repo** (los de forks caen
   en `ubuntu-latest`). Es la expresión del modelo que el plan cita, y el plan la fija de
   forma literal, así que se respetó. Queda anotado porque el runner tiene Docker y red.
2. **Puerta del CI.** El filtro `--jq` del plan trata `skipped` como aprobado y consulta
   sólo la primera página de `check-runs` (suficiente mientras haya un solo job). Es
   literal del plan; si más adelante el repo crece, conviene pasar a la protección de
   rama de GitHub como autoridad.
3. **`/healthz` en claro.** La URL por defecto es `http://100.88.136.51:8095/healthz`: va
   por Tailscale (WireGuard cifrado) a la IP de tailnet del propio host, y el puerto sólo
   escucha en `tailscale0`. Poner HTTPS exigiría un certificado en el host.
4. `universal-pattern-detector --todo` reporta 9 hallazgos BAJO, todos preexistentes en
   `app/alerts.py` y `app/main.py` (clases grandes, listas largas de parámetros). No son
   de este plan y `app/` está explícitamente fuera de alcance.
5. **Candado huérfano.** El candado es un directorio (`mkdir`), así que si la máquina se
   reinicia o el script muere con `SIGKILL` en pleno ciclo, el directorio queda y las
   corridas siguientes salen con «ocupado» hasta que alguien lo borre a mano. Es
   consecuencia directa del contrato del plan («salir sin tocar el candado ajeno»), que
   prioriza no robarle el candado a otra corrida por encima de recuperarse de un
   proceso muerto. Si molesta, la salida es poner un `rm -rf` del candado al instalar
   la unidad, no cambiar el paso 1.

## Comprobaciones extra (fuera del plan, solo evidencia)

- `actionlint .github/workflows/ci.yml` → 0. Valida el YAML y la sintaxis de las
  expresiones de Actions, que el test del plan no cubre (el test solo busca cadenas).
- `systemd-analyze verify` sobre las dos unidades → 0 (el aviso que sale es de
  `anydesk.service`, unidad ajena).
- `docker compose -f … --project-directory … config --quiet` → 0: la línea de comando
  exacta del paso 9 es válida con el Compose instalado (v5.5.1), sin desplegar nada.
- Los tres pasos del workflow ejecutados en el host tal como los haría el runner:
  `docker build -q -t xeon-monitor-ci .` → 0, y el ciclo venv + `pip install` + suite
  completa → 95 tests en verde. El CI no fallaría en su primer push.
- Prueba de humo del script contra el repo real, sin remoto todavía: ver arriba.

## Fuera de alcance, pendiente del arquitecto

Crear el repo privado `buguenocesar92/xeon-monitor`, hacer push, definir
`RUNNER_CI=xeon`, sumar el repo al `CI_REPOS` de la instancia personal y reiniciar su
despachador; e instalar y activar las unidades systemd en el host.
