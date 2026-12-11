# Plan: el candado del despliegue continuo no sobrevive a un corte (`monitor-cd-candado`)

Objetivo: que `scripts/cd-desplegar.sh` no pueda volver a quedar respondiendo «ocupado» para siempre después de un
reinicio o de un proceso muerto, y cerrar lo que quedaba del plan `monitor-cicd-pruebas` (nunca sellado).

## Diagnóstico

- `scripts/cd-desplegar.sh:25-29`: el candado es `mkdir "$CD_ESTADO/candado"` y solo se quita con `trap ... EXIT`.
  Un `trap EXIT` no corre si al proceso lo matan con SIGKILL o el equipo se apaga. El 28-nov 08:16:06 un reinicio cortó
  la corrida durante el `git fetch`; el directorio quedó y desde entonces cada corrida (cada 2 min) respondió «ocupado»
  con salida 0: 30 horas sin despliegue y sin aviso. El directorio se quitó a mano el 29-nov 14:23.
- `tests/test_cicd.py:206-215`: `test_candado_ajeno` fija justamente el comportamiento defectuoso (un directorio sin
  dueño bloquea) y `test_candado_propio_se_libera` solo cubre la salida normal.
- Plan `monitor-cicd-pruebas` (sin sellar, con `critica-plan.md` en OBJECIONES): casi todo lo que pedía ya está en
  `tests/test_cicd.py` desde el commit ce2000c (valor por defecto de `CD_REPO`, token aleatorio `cd.token` que no sale por
  ningún canal, `FETCH`/`GH_AUTH`/`GH_API` fallando sin aviso, stub `sleep`). Las tres objeciones de su crítica quedan
  resueltas así: (1) el comando de pytest de este plan no usa `docker run` ni `&&` dentro de una macro; (2) el token ya no
  es una cadena fija: el fixture lo genera (`cd.token`, `tests/test_cicd.py:31`) y los tests lo leen de ahí; (3) el stub
  `curl` ya lee `cfg-CURL` (`tests/test_cicd.py:53`). Lo único que falta de ese plan es el caso «al primer éxito de salud
  no se duerme», que se agrega acá.
- `flock` está en `/usr/bin/flock` (util-linux) y la unidad `deploy/systemd/xeon-monitor-cd.service` lleva `/usr/bin` en
  el `PATH`. Las VMs del CI corren Ubuntu con util-linux: `flock` existe ahí también.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa en un script lineal (cambiar la primitiva
  del candado); no hay estructura nueva ni tres casos que la justifiquen.

## Tarea 1 — Candado con `flock` y sus tests

Archivos: `tests/test_cicd.py`, `scripts/cd-desplegar.sh`. Ningún otro.

### 1a. Tests primero (rojo)

En `tests/test_cicd.py`:

- Agregar a los imports del encabezado (orden alfabético): `import fcntl`, `import signal`, `import sys`.
- **Borrar** `test_candado_ajeno` y `test_candado_propio_se_libera` (líneas 206-215) y poner en su lugar exactamente:

```python
def _toma_candado(estado):
    """Toma el candado como lo haría otra corrida viva: flock(2) exclusivo sobre el archivo."""
    estado.mkdir(parents=True, exist_ok=True)
    f = open(estado / "candado.lock", "w")
    fcntl.flock(f, fcntl.LOCK_EX | fcntl.LOCK_NB)
    return f


def test_candado_ajeno_vivo(cd):
    f = _toma_candado(cd.estado)
    try:
        r, log = cd.correr()
    finally:
        f.close()
    assert r.returncode == 0 and "ocupado" in r.stdout
    assert "fetch" not in log and not _avisos(log)


def test_candado_huerfano_de_un_corte_no_bloquea(cd):
    # Lo que dejó el reinicio del 28-nov: el directorio del candado viejo y nadie vivo detrás.
    (cd.estado / "candado").mkdir(parents=True)
    (cd.estado / "candado.lock").write_text("")
    r, log = cd.correr()
    assert r.returncode == 0, r.stderr
    assert "ocupado" not in r.stdout
    assert "fetch -q origin main" in log
    assert (cd.estado / "desplegado").read_text().strip() == B
    assert not (cd.estado / "candado").exists()


def test_candado_muere_con_su_proceso(cd):
    cd.estado.mkdir(parents=True)
    ruta = cd.estado / "candado.lock"
    codigo = ("import fcntl,sys,time\nf=open(sys.argv[1],'w')\nfcntl.flock(f,fcntl.LOCK_EX)\n"
              "print('tomado',flush=True)\ntime.sleep(60)\n")
    p = subprocess.Popen([sys.executable, "-c", codigo, str(ruta)], stdout=subprocess.PIPE, text=True)
    try:
        assert p.stdout.readline().strip() == "tomado"
        r, log = cd.correr()
        assert "ocupado" in r.stdout and "fetch" not in log
    finally:
        p.send_signal(signal.SIGKILL)
        p.wait()
    r, log = cd.correr()
    assert r.returncode == 0, r.stderr
    assert "ocupado" not in r.stdout and "fetch -q origin main" in log


def test_candado_propio_queda_libre_al_terminar(cd):
    cd.correr()
    _toma_candado(cd.estado).close()


def test_candado_que_no_se_puede_abrir_falla_sin_desplegar(cd):
    (cd.estado / "candado.lock").mkdir(parents=True)
    r, log = cd.correr()
    assert r.returncode != 0
    assert "fetch" not in log and "docker" not in log


def test_al_primer_exito_de_salud_no_duerme(cd):
    r, log = cd.correr(CD_INTENTOS="3")
    assert r.returncode == 0, r.stderr
    assert sum(linea.startswith("curl ") for linea in log.splitlines()) == 1
    assert not any(linea.startswith("sleep ") for linea in log.splitlines())
```

No tocar el fixture `cd` ni los demás tests.

Verificación del rojo (antes de tocar el script), registrada con `--rojo`:

```
bash $S/verificar.sh monitor-cd-candado 1 --rojo 'PYTHONDONTWRITEBYTECODE=1 /home/cesar/ai-worktrees/_venvs/xeon-monitor/bin/python -m pytest -q -p no:cacheprovider tests/test_cicd.py'
```

Salida esperada: 4 fallos (`test_candado_ajeno_vivo`, `test_candado_huerfano_de_un_corte_no_bloquea`,
`test_candado_muere_con_su_proceso`, `test_candado_que_no_se_puede_abrir_falla_sin_desplegar`); el resto pasa.
(El arquitecto lo ejecutó en una copia: 4 failed.)

### 1b. Arreglo (verde)

En `scripts/cd-desplegar.sh`, reemplazar el bloque del paso 1 (el comentario «# 1. Candado…», el `mkdir -p`, el
`if ! mkdir …` y el `trap`) por:

```bash
# 1. Candado: una sola corrida a la vez. Es un flock sobre un descriptor de este
#    proceso: el kernel lo suelta cuando el proceso termina, también si lo matan
#    o el equipo se reinicia. El candado anterior era un directorio, sobrevivió
#    a un reinicio y dejó el despliegue respondiendo "ocupado" sin aviso.
mkdir -p "$CD_ESTADO"
exec 9>"$CD_ESTADO/candado.lock"
if ! flock -n 9; then
    echo "ocupado"
    exit 0
fi
# Resto del candado anterior: un directorio que ya no significa nada.
rmdir "$CD_ESTADO/candado" 2>/dev/null || true
```

Contrato:
- El archivo `candado.lock` no se borra nunca (borrarlo abriría una carrera entre dos corridas).
- No queda ningún `trap` que dependa del candado. No se agrega ningún otro `trap`.
- Si `candado.lock` no se puede abrir, `exec` falla y `set -e` corta con salida distinta de 0 antes del `fetch`.
- El resto del script (pasos 2 a 10) no cambia.

Verificación:

```
bash $S/verificar.sh monitor-cd-candado 1 'PYTHONDONTWRITEBYTECODE=1 /home/cesar/ai-worktrees/_venvs/xeon-monitor/bin/python -m pytest -q -p no:cacheprovider tests/test_cicd.py && shellcheck scripts/cd-desplegar.sh && bash -n scripts/cd-desplegar.sh'
```

Salida esperada: `28 passed` en `tests/test_cicd.py` (0 fallos), shellcheck sin salida, código 0.

Criterios de aceptación:
- Los seis tests de 1a están en el archivo tal cual y pasan; no queda ningún test que cree el directorio `candado`
  como candado vigente.
- `grep -c 'mkdir "$CD_ESTADO/candado"' scripts/cd-desplegar.sh` → 0 y `grep -c 'flock -n 9' scripts/cd-desplegar.sh` → 1.

Commit (uno solo, `git commit --only -- tests/test_cicd.py scripts/cd-desplegar.sh`), mensaje:
`El candado del despliegue es un flock: un reinicio ya no lo deja tomado para siempre`.
Sin atribución a ninguna IA ni `Co-Authored-By`.

## Verificación final

Cada comando por separado con `bash $S/verificar.sh monitor-cd-candado final '<comando>'`:

1. `PYTHONDONTWRITEBYTECODE=1 /home/cesar/ai-worktrees/_venvs/xeon-monitor/bin/python -m pytest -q -p no:cacheprovider`
   → 0 fallos (104 passed).
2. `red-team-fuzzer .` → salida 0.
3. `universal-pattern-detector --with-semgrep .` → salida 0.

El venv `/home/cesar/ai-worktrees/_venvs/xeon-monitor` ya existe con `requirements.txt` y `requirements-dev.txt`
instalados: no crear otro dentro del repo ni instalar nada.

## Fuera de alcance

- Las unidades systemd, el workflow de CI, `docker-compose.yml`, `app/` y el README.
- Avisar por Telegram cuando el CD no corre: es el carril `monitor-vigila-servicios`.
- Borrar `.superpowers/minimax/monitor-cicd-pruebas/` o los logs sueltos del checkout principal.
- Push, PR y merge: los hace el arquitecto después de la revisión.

PLAN_LISTO
