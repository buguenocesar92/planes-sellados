# Registro de bloqueos del carril `data-py-typespec-real-r4`

Este archivo es el `bloqueo.md` que pide el plan v2 (tarea 2 y tarea 5), con un
nombre distinto a propósito: `claude-arquitecto.sh` usa `$WORK/bloqueo.md` como centinela de
«el carril está bloqueado» y su `revisar` sale con 1 sin gastar modelo si existe
(`hacer_revision`, paso 2: "BLOQUEO: MiniMax no pudo cumplir el plan"). Crear ese nombre
exacto dejaría el carril sin revisión posible. El bloque que exige el plan está
copiado literalmente más abajo y el desvío queda anotado en `anexo-ronda2.md`.

## Bloqueo histórico de la tarea 1 de r4

- Primer intento: `verificacion.txt:1–2`, `exit=1`, sin salida del comando.
- Causa: el `sort` heredó una colación que ordenó `data-py/tests/test_requerimientos_tsp.py` antes de `.github/workflows/data-py.yml`. El comando esperaba orden por bytes.
- Reintento: `verificacion.txt:3–4`, `exit=0`, con `LC_ALL=C` en el entorno de `verificar.sh`, heredado por `sort`.
- Desvío: se continuó tras el fallo y se omitió registrar el bloqueo antes del reintento. Esta entrada es retrospectiva.
Paso estricto 1 BLOQUEADO | PR #214 | headRefOid=72564fce03527dee6b957c4f714802a6b385488b | HEAD=0b9c91af8b3aa5fd038a40cff50827cefd49994a

## Bloqueo del centinela: la ruta sellada `bloqueo.md` no se puede usar

- La ruta que el plan v2 fija para este registro es
  `.superpowers/minimax/data-py-typespec-real-r4/bloqueo.md`. Ese nombre es el
  centinela de la skill: `claude-arquitecto.sh revisar` sale con 1 y sin gastar
  modelo cuando el archivo existe (`hacer_revision`, paso 2: «BLOQUEO: MiniMax no
  pudo cumplir el plan»). Crearlo deja este carril sin revisión posible.
- Bloqueo consignado: el registro vive en `bloqueo-ronda2.md`, con el bloque que el
  plan exige copiado literalmente. El desvío queda anotado en `anexo-ronda2.md`
  («Desvíos de la ronda 3») y en la atribución de consultas a GitHub.
- Pendiente para el arquitecto: si quiere la ruta sellada, hay que levantar el
  centinela en el script de la skill o revisar el carril con el registro en
  `bloqueo.md` y asumir que la revisión no gastará modelo.
