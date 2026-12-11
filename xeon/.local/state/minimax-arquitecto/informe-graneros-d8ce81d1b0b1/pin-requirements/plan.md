# Plan: fijar versiones en requirements.txt (informe-graneros)

## Diagnóstico

- El CVE_Watcher marca `ERROR_AUDITORIA: pip-audit (rc=1)` para informe-graneros desde el 24-nov
  (`~/Dev/reports/muni/cve-2026-11-26.md:296`).
- Causa: `/home/cesar/Dev/ai-core/cve_watcher.py:770-786` ejecuta
  `pip-audit -r requirements.txt --format json --progress-spinner off --disable-pip --no-deps`, que exige versiones
  fijas, y `requirements.txt:1-5` lista paquetes sin versión → `ERROR: requirement markdown-it-py is not pinned`.
- Versiones instaladas y en uso hoy en `.venv` (verificadas con importlib.metadata): markdown-it-py 4.3.0,
  mdit-py-plugins 0.7.0, pygments 2.21.0, pillow 13.0.0, pypdf 7.1.1, mdurl 0.1.2 (dependencia de markdown-it-py).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es fijar versiones en un archivo de dependencias, no hay diseño.

## Tarea 1

Archivo: `requirements.txt` (reemplazar su contenido completo por exactamente esto):

```
markdown-it-py==4.3.0
mdit-py-plugins==0.7.0
pygments==2.21.0
pillow==13.0.0
pypdf==7.1.1
mdurl==0.1.2
```

Verificación (antes del cambio debe fallar, después pasar):

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh pin-requirements 1 '/home/cesar/Dev/ai-core/.venv/bin/pip-audit -r requirements.txt --format json --progress-spinner off --disable-pip --no-deps > /dev/null'
```

Salida esperada: código 0 (si pip-audit reporta vulnerabilidades sale 1: en ese caso subir SOLO el paquete afectado a
la versión parcheada mínima que indique pip-audit, reinstalar en `.venv` con `.venv/bin/pip install -r requirements.txt`
y comprobar que `./informe-graneros --help` sigue funcionando).

Criterios de aceptación:
- Todas las líneas con `==`.
- `./informe-graneros --help` sale 0 (registrar con `verificar.sh pin-requirements final './informe-graneros --help'`).
- Commit: `git commit --only -- requirements.txt -m "fix(deps): fija versiones para que pip-audit pueda auditar"`.

## Fuera de alcance

- Cambiar cve_watcher.py. Publicar (el repo no tiene remoto).

PLAN_LISTO
