# Bloqueo: el hook de revisión de seguridad invalida el criterio 2 de la Tarea 3

M1 y M2 están implementados, probados y aprobados. El problema es **solo** la Tarea 3 (M3).

## Qué exige el plan v1 (y qué el hook marca como incorrecto)

El plan v1 pide contención **léxica** de las rutas del manifiesto, con esta razón escrita:

> La contención es léxica a propósito: un repo del manifiesto que sea un symlink dentro
> de la raíz (aunque apunte fuera) es legítimo; un `path:` absoluto o con `..` que sale, no.

y con este criterio de aceptación:

> 2. `x/../repo-ok` (un `..` que no sale) y el symlink `enlace` dentro de la raíz se siguen auditando.

El hook `security-guidance@claude-code-plugins` marca eso como **[MEDIUM] Path Traversal /
Symlink Containment Bypass** en `audit-ecosistema-patrones.py`, función `_dentro_de`:

```
candidato = os.path.normpath(os.path.join(raiz_lexica, relativo))
if candidato == raiz_lexica or candidato.startswith(raiz_lexica.rstrip(os.sep) + os.sep):
    return candidato
```

Motivo del hook: la comparación es léxica, así que un `path:` del manifiesto que sea un symlink
**dentro** de la raíz pero que apunte **fuera** (por ejemplo `/etc`, `/home/cesar/.ssh`) se sigue
auditando, y el auditor reporta el inventario de archivos de ese destino.

Fix sugerido por el hook: resolver candidato y raíz antes de comparar, y rechazar salvo que el
candidato resuelto esté dentro de la raíz resuelta. **Eso contradice el criterio 2 del plan v1.**

## Por qué el bypass es real y por qué endurecer no cuesta nada

El bypass es real: `_dentro_de` solo mira la forma de la ruta, y el `.resolve()` posterior
(`ruta = (base / relativo).resolve()`) sigue el symlink sin volver a comprobar la contención.

Endurecer no cuesta nada en el ecosistema real, comprobado empíricamente:

| Comprobación | Resultado |
|---|---|
| `~/Dev/mani.yaml` (25 proyectos declarados) con ruta que sale de la raíz en léxico | **0** |
| `~/Dev/mani.yaml` con ruta dentro en léxico pero fuera al resolver (symlink) | **0** |
| Directorios repo que sean symlink bajo `~/Dev/muni/*` o `~/Dev/personal/*` | **0** (solo symlinks de archivo: `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, y dos `node_modules`) |

El caso "legítimo" que el plan v1 protegía **no existe hoy**. Y el auto-descubrimiento
(`escanear_repos`) sigue resolviendo symlinks por diseño, así que un repo enlazado dentro de
`muni/` o `personal/` se sigue encontrando aunque se endurezca la vía declarada del manifiesto.

## Motivo exacto del bloqueo

El criterio de aceptación 2 de la Tarea 3 y la razón de diseño de `_dentro_de` deben cambiar:
la contención pasa de **léxica** a **sobre la ruta resuelta**, y el test `repo-enlace` (symlink
dentro de la raíz que apunta fuera) pasa a **rechazarse con AVISO** en vez de auditarse.

Es un cambio de criterio de aceptación, no una implementación: por eso lo planner decide el
arquitecto y no esta sesión.

## Lo que NO cambia

- M1 (`universal-pattern-detector`, `pattern-detector.py`): implementado, verde, aprobado.
- M2 (`audit-ecosistema-patrones.py`, escape de Markdown/HTML): implementado, verde, aprobado.
- `escanear_repos` y su permeabilidad por symlink: fuera de alcance, se mantiene.
- La salida `--json` del auditor y el JSON del detector: fuera de alcance, no se escapan.

## Estado en el momento del bloqueo

Rama `feature/minimax-refactoring-guru-arquitecto`, HEAD `0bfa3b4`, 5 commits locales, sin push
ni merge. Suite completa en verde (109 tests). Revisión ronda 1: `VEREDICTO: APROBADO` con dos
observaciones no bloqueantes, la segunda ya atendida en `0bfa3b4`.
