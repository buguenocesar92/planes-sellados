# Integración del fix de `filelock` (CVE) — hefesto-anonimizador

- **Fecha:** 2026-12-09
- **Repo:** `/home/cesar/Dev/personal/hefesto-anonimizador`
- **Rama:** `bugfix/strix-hefesto-anonimizador-2026-10-20`
- **Commit:** `b879b6d15a14812332218f31e17a70da8062a65e` (local, **sin push**)

## Contexto

El repo es **Python**: no hay `composer.json`, el lock es `requirements.lock` y la
herramienta de auditoría equivalente a `composer audit` es `pip-audit` sobre la API
de OSV. La CI real del repo usa **Trivy** (`trivy fs --scanners vuln --severity
HIGH,CRITICAL --ignore-unfixed`).

El carril anterior dejó el fix escrito pero no integrado: `4167d69` en el worktree
anidado `hefesto-anonimizador/.worktrees/cve-20261208` (rama `fix/cve-2026-12-08`),
cuyo padre es `origin/main` (`226f2cb`). El worktree anidado **no se tocó ni se borró**.

## El fix (`4167d69`)

Cambia **solo** `requirements.lock`: `filelock` 4.2.4 → 4.3.3 con sus hashes.
No toca `composer.json`/`pyproject.toml` ni añade tests.

```diff
-filelock==4.2.4 \
-    --hash=sha256:301241438c57936ef93f4243a94f2559022268bfcf9b375a9a72eb0f8db8358e \
-    --hash=sha256:c6d8663535e1650ee430507b4ffbac7b464dd64b7647ea0112a9f406499d163d
+filelock==4.3.3 \
+    --hash=sha256:91d2427a74e2a5e78a1c94fc348dc8803b5f3f64dc5d6e6bab10bad29278650f \
+    --hash=sha256:a03c1dac54ffe24bd0e8478b37aa19d8f89186a9ccc90e2acac88ad809deb3b3
     # via
     #   huggingface-hub
     #   tldextract
     #   torch
```

**El fix es correcto y completo.** Verificado contra PyPI y contra la API de OSV:

- Los dos hashes del lock son los reales de `filelock 4.3.3`
  (wheel `a03c1dac…`, sdist `91d2427a…`). `requires_python >=3.11`, compatible con
  el `>=3.12,<3.13` del proyecto. Sin dependencias.
- OSV para `filelock`: **4.2.4 → 30 avisos**, **4.3.0 → 0**, **4.3.3 → 0**. El parche
  mínimo que cierra los 30 es 4.3.0; 4.3.3 los cierra igual.
- `requirements-modelos.lock` no fija `filelock`; ningún otro lock del árbol lo fija.

## Auditoría antes / después (API de OSV, barrido de los 72 paquetes del lock)

| Estado | `filelock` | Avisos | Severidad |
|---|---|---|---|
| `origin/main` (lock viejo) | 4.2.4 | **30** | 5 MODERATE, 25 LOW |
| `4167d69` (fix) | 4.3.3 | **0** | — |
| Rama del checkout **antes** | 4.0.9 | **45** | 1 CRITICAL, 15 MODERATE, 27 LOW, 1 HIGH |
| Rama del checkout **después** | 4.3.3 | **5** | 1 CRITICAL, 2 MODERATE, 1 LOW |

Los 5 que quedan en la rama **no son de `filelock`** y son de un árbol viejo:

- `certifi 2026.7.22` → CVE-2026-144304 (**CRITICAL**)
- `opentelemetry-api 1.45.0` → CVE-2026-126360, CVE-2026-114603 (MODERATE)
- `setuptools 84.0.0` → GHSA-xmj3-9gf7-h52w (LOW)

Los tres ya están corregidos en `origin/main` (`certifi 2026.10.23`,
`opentelemetry-api 1.45.2`, `setuptools 84.2.1`), que por eso da 30 avisos (solo de
`filelock`) y no 45. La rama del checkout además arrastraba **10 avisos extra de
`filelock`**, uno de ellos HIGH (CVE-2026-112940, `ReadWriteLock` + symlink, corregido
en 4.2.1).

`pip-audit 2.10.1` (PyPI y `--vulnerability-service osv`) no reporta ninguno de estos
avisos: no los ve. La API de OSV directo sí.

## Integración

`git cherry-pick 4167d69` **da conflicto** en `requirements.lock`: el padre del fix
(`226f2cb`, `filelock` 4.2.4) y la rama (`92ba07b`, `filelock` 4.0.9) cambiaron el
mismo bloque. Se abortó el cherry-pick (dejando el árbol intacto) y se replicó el
cambio a mano, tomando el bloque **byte a byte** del commit de referencia, con
`git commit --only -- requirements.lock`:

```diff
-filelock==4.0.9 \
-    --hash=sha256:635e7d67fa92654eed444e75e9ca18426d34e77ad9c469bf4373f75a932f7b22 \
-    --hash=sha256:9287fd61b99a806e5202be29a83034c0808a1b9830e820537c2f5773981f7eeb
+filelock==4.3.3 \
+    --hash=sha256:91d2427a74e2a5e78a1c94fc348dc8803b5f3f64dc5d6e6bab10bad29278650f \
+    --hash=sha256:a03c1dac54ffe24bd0e8478b37aa19d8f89186a9ccc90e2acac88ad809deb3b3
```

### Verificación

- `.venv` del checkout: venía con `filelock 4.0.9` (con el HIGH) → sincronizado a
  **4.3.3** (`uv pip install filelock==4.3.3`, sin tocar el resto).
- `pytest -q` → **885 passed**, 1 warning, 48.47 s, **exit 0**.
- `ruff check .` → *All checks passed!* (exit 0).
- `ruff format --check .` → *49 files already formatted* (exit 0).
- Árbol de trabajo limpio. Sin push, PR, merge, release ni despliegue.

### Commit

```
b879b6d fix(seguridad): sube filelock a 4.3.3 y cierra 30 advisories de OSV

filelock llega transitiva (huggingface-hub, tldextract, torch). En
origin/main estaba en 4.2.4 con 30 avisos (5 MODERATE, 25 LOW) y en esta
rama en 4.0.9, que suma 10 avisos mas, uno HIGH (CVE-2026-112940). El
parche minimo que los cierra es 4.3.0.

Integra el fix ya escrito en 4167d69 (rama fix/cve-2026-12-08): solo
cambia filelock en requirements.lock, sin mover el resto del arbol.
Verificado contra la API de OSV: el lock de la rama pasa de 45 avisos a 5;
los que quedan (certifi, opentelemetry-api, setuptools) ya estan
corregidos en origin/main.
```

Sin atribución a IA. Hooks intactos (sin `--no-verify`).

## Topología (relevante para el cierre)

`92ba07b` (HEAD de la rama del checkout) es **ancestro de `origin/main`**: la rama
`bugfix/strix-hefesto-anonimizador-2026-10-20` es de octubre y ya está integrada en
`main`. `226f2cb` (`origin/main`) es el padre directo de `4167d69`.

## Qué queda pendiente (otro carril: implica push)

1. **`origin/main` sigue vulnerable**: conserva `filelock 4.2.4` con los 30 avisos.
   Nada de esto se puede cerrar sin publicar. Lo natural es publicar la rama que ya
   existe, `fix/cve-2026-12-08` (`4167d69`), cuyo padre es exactamente `origin/main`:
   el merge sería fast-forward, sin conflictos, y dejaría `main` en **0 avisos**.
2. **No conviene integrar esta rama a `main`.** `b879b6d` está sobre un árbol viejo:
   un merge de `bugfix/strix-hefesto-anonimizador-2026-10-20` a `main` daría
   conflicto en `requirements.lock` (base 4.0.9 / main 4.2.4 / rama 4.3.3) y podría
   reintroducir el CRITICAL de `certifi`, los 2 MODERATE de `opentelemetry-api` y el
   LOW de `setuptools`, que en `main` ya están corregidos. Si se quiere conservar
   `b879b6d`, hay que rebasarlo sobre `origin/main` (queda 4.2.4 → 4.3.3 limpio).
3. `origin/main` sin el fix sigue con 30 avisos: 5 MODERATE y 25 LOW, todos con
   parche disponible (4.3.0). No hay LOW/MODERATE "sin parche" que anotar.
4. **No verificado con Trivy**: no hay binario `trivy` en el host y no se usó Docker.
   Con `filelock` 4.0.9 la CI del repo (`--severity HIGH,CRITICAL`) fallaría por
   CVE-2026-112940; con 4.3.3 no queda nada por encima de LOW en el árbol del fix.
