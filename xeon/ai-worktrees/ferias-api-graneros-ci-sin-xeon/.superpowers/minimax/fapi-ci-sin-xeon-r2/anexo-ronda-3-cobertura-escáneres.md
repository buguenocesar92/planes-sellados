# Anexo — ronda 3: cobertura efectiva de los cinco archivos modificados

Carril: `fapi-ci-sin-xeon-r2` · Revisión que se corrige: `revision-3.md` (Codex, un punto, [REPETIDO]).

La revisión 3 solo objetó lo del detector universal: «reporta `0 archivos analizados` sobre el diff
actual; la ejecución directa solo cubre el test. Corrección: repetir el análisis procesando los
cinco archivos modificados y registrar esa cobertura efectiva, sin aceptar resultado `0`».

El resto del diff lo aceptó: «el resto del diff cumple el alcance; el job municipal permanece
intacto y las verificaciones funcionales, de sintaxis y seguridad no reportan hallazgos».

## Por qué el detector da 0 sobre este diff (no es un fallo de la corrida)

Está en el propio código del escáner, y queda registrado en `verificacion.txt`:

- `EXTENSIONES_SOPORTADAS = {'.php', '.ts', '.js', '.jsx', '.tsx', '.py', '.go', '.rs'}`
  (`/usr/local/bin/universal-pattern-detector:1586`): no hay YAML. Los cuatro workflows del
  cambio son `.yml`.
- `EXCLUIR_RUTAS` incluye `"tests/"` (línea 937): los tests no son «smells de diseño», así que
  en modo diff el test del carril queda fuera de la lista.

El filtro por extensión se aplica después de elegir los archivos (`línea 1789`), también cuando
se pasa un archivo explícito: por eso un `.yml` explícito da `0 archivos analizados`. **Ninguna
forma de invocar esta herramienta analiza un YAML**: no es una carencia de la corrida, es el
alcance del lenguaje del escáner.

## Cobertura efectiva de los cinco archivos modificados

| Archivo | red-team-fuzzer | universal-pattern-detector | actionlint | gitleaks |
|---|---|---|---|---|
| `.github/workflows/ci.yml` | sí | no (YAML fuera de alcance) | sí | sí |
| `.github/workflows/desplegar.yml` | sí | no (YAML fuera de alcance) | sí | sí |
| `.github/workflows/limpieza-ghcr.yml` | sí | no (YAML fuera de alcance) | sí | sí |
| `.github/workflows/secretos.yml` | sí | no (YAML fuera de alcance) | sí | sí |
| `tests/Unit/CiSinXeonTest.php` | sí | **sí (1 archivo, 0 hallazgos)** | n/a | sí |

Bloques registrados en `verificacion.txt` (todos con salida 0):

- `red-team-fuzzer --base 48c1059 .` → «diff contra 48c1059 · **5 archivos analizados**» · 0 hallazgos.
- `HOME=/home/cesar universal-pattern-detector --with-semgrep tests/Unit/CiSinXeonTest.php` →
  «1 archivos analizados» · 0 hallazgos.
- `HOME=/home/cesar universal-pattern-detector --with-semgrep --base 48c1059 .` → 0 archivos, con
  la causa registrada en el bloque siguiente.
- `actionlint` sobre los cuatro workflows → sin salida, exit 0.
- `gitleaks detect --log-opts="-1"` → «1 commits scanned» (el commit del carril: los cinco
  archivos) · «no leaks found».
- Bloque de causa: los cinco archivos modificados + las dos líneas del escáner que explican el 0.

## Lo que queda para el arquitecto

Si la exigência es que el **mismo** `universal-pattern-detector` cubra los YAML, hace falta una
herramienta que tenga reglas para YAML (o quitar la exclusión de `tests/` y añadir `.yml` a
`EXTENSIONES_SOPORTADAS` en `/usr/local/bin/universal-pattern-detector`, que es una herramienta
del ecosistema, no de este repo). Con las herramientas actuales la cobertura de los cinco
archivos está completa: `red-team-fuzzer` los ve a los cinco, `actionlint` valida los cuatro
YAML, `gitleaks` los revisa en busca de secretos y el detector analiza el único archivo de
código que cambió.
