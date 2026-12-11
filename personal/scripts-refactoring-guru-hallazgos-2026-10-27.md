# scripts — hallazgos de seguridad y code review del refactoring-guru (2026-10-27)

**Contexto:** la continuación `continuacion-20261027-refactoring-guru-validacion` quedó
APROBADA por `claude-api` en 3 rondas y el slug anterior `refactoring-guru-arquitecto`
quedó CONFIRMADO (cola de provisionales vacía). Después de ese cierre, una auditoría de
seguridad y un code review —más la verificación propia— encontraron defectos que la
revisión del arquitecto NO vio, porque revisó sobre `verificacion.txt` y el diff, sin
ejecutar el código.

**Todos los hallazgos están reproducidos en esta máquina**, no son sospechas.

## Veredicto de la auditoría de seguridad

**0 ALTO de seguridad classical; 3 MEDIO y 4 BAJO, todos reales.** El requisito
explícito del plan —solo lectura sobre los repos auditados— **se cumple y está
verificado**, no solo por los tests sino por medición independiente: el detector copia
el índice git a `tempfile.mkdtemp()` y fija `GIT_INDEX_FILE`; el índice, el working tree
y el HEAD quedan idénticos, incluso con semgrep.

## Hallazgos corregidos en esta tanda

**M1 — DoS: symlink a `/dev/zero` cuelga los dos detectores.**
La rama no-git de `seleccionar()` (`universal-pattern-detector:970-976`) no filtra
symlinks ni mira el tamaño; `pattern-detector.py:951-964` no tiene ninguno de los dos
guardas. `MAX_BYTES` no protege porque `st_size` de `/dev/zero` es 0. Reproducido: ambos
se cuelgan (timeout 12 s). Segundo vector: un archivo de 5.4 MB también se analiza en la
rama no-git, pese al tope de 2 MB. En un repo git no hay cuelgue (la rama git ya tiene
el guard `p.is_file() and not p.is_symlink()`).

**M2 — HTML crudo en el reporte.** `_celda` (`audit-ecosistema-patrones.py:138-143`)
escapa solo `|` y saltos de línea. El nombre del repo (descubrimiento automático) entra
crudo en 3 lugares del reporte. Reproducido: `<img src=x onerror=alert(1)>` aparece
literal.

**M3 — Las rutas del manifiesto no se confinan a la raíz del ecosistema.**
`audit-ecosistema-patrones.py:284-285`: un `path:` absoluto o con `..` se audita sin
aviso. Reproducido.

## Hallazgos pendientes (segunda tanda)

**M4 — Off-by-one en LONG_METHOD: los dos detectores DECIDEN DISTINTO en el umbral.**
Método de 51 líneas: el principal dice "51 líneas → SÍ conviene"; el secundario no lo
reporta. La diferencia de 1 línea cae justo en el umbral (>50). El plan exige paridad de
decisión.

**A1 — El extractor escribe el catálogo incompleto ANTES de validarlo.**
`extract-refactoring-guru.py`: 1400 escribe la salida, 1406 el **archivo versionado en
git**, 1427 lo copia a `~/.config` (primer path que lee el detector) y **1429** valida
(20/15, por debajo de los 22/23 reales). Con 20/15 sale 0 diciendo "[OK] catalogo
escrito", dejando el snapshot del repo incompleto.

**A2 — Un cambio en el HTML del sitio produce un catálogo hueco que `--dry-run-check`
aprueba.** El validador exige que existan las 4 claves, nunca que tengan contenido.

**A3 — `_tiene_cache` da True con UN SOLO HTML** (`extract:1197-1202`): una caché a
medias arma un catálogo parcial y lo escribe sobre el snapshot versionado.

**A7 — Escritura no atómica** del archivo versionado (`write_text` directo): un Ctrl-C
deja JSON truncado en un archivo trackageado.

**A4 / A5 / A6 / A8 / A9** — muestra de 5000 hallazgos que decide refactorizaciones;
exit 0 si fallan todos los repos; la copia a `~/.config` que falla en silencio; caché
HTML sin validar; los 22/23 hardcodeados sin consultar el índice del sitio.

**Cobertura faltante** — 6 tests que no prueban lo que dicen: uno vacío, tres que
dependen de rutas absolutas de esta máquina o comparan el snapshot consigo mismo, uno
que es un grep del fuente, y el efecto colateral de que la suite reescribe el
`catalog.json` trackageado.

## Falsos positivos descartados (con motivo)

- **SSRF**: la URL es constante (`extract:75`), sin flag `--url`.
- **Escritura en el repo auditado**: verificado empíricamente (índice y working tree
  intactos, incluso con semgrep).
- **`shell=True`**: ninguno; todos los `subprocess` con lista de argv.
- **Semgrep a la red**: solo config local, `--metrics=off`.
- **Lectura de secretos**: solo se abren extensiones de código; `.env`, `id_rsa`,
  `/etc/shadow` quedan fuera.
- **YAML**: `yaml.safe_load`, nunca `yaml.load`.
- **Ejecución de código del repo escaneado**: solo `ast.parse` y regex.
- **Ruta `tests`**: falso positivo del revisor; `os.walk` parte de la raíz del repo, así
  que un repo dentro de una carpeta llamada `tests` sí se analiza (probado).
- **`declare(strict_types=1)`**: no existe en ninguno de los dos ejecutables.
- **O(n²) en el número de línea**: usa `bisect` (O(log n)).

## Destino de los 3 repos obsoletos del manifiesto

Los tres **sí existieron** y se perdieron en la reubicación de octubre.

| Repo | En disco | En GitHub | Veredicto |
| --- | --- | --- | --- |
| `rescate-admin-muni` | no | **sí**: `muni-graneros/rescate-admin-muni`, mismo SHA | el `path:` le falta el prefijo `muni/` |
| `muni-kit-host` | no | no (404) | eliminado; solo queda el snapshot del 26-ago |
| `sistema-universal` | no | no (404) | era un placeholder del grupo KraftDo |

`mani.yaml` no se editó: en dos de los tres casos la decisión (retirar o recuperar, y
en el caso del JV con Gastón Leiva si se toca la entidad compartida) es de César.
