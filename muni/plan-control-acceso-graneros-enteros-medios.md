# Plan

Terminar en `control-acceso-graneros` el barrido de `(int) env()` (gravedad media/baja): una variable vacía, booleana o con texto ya no
deja estos valores en 0.

## Diagnóstico (origin/develop)

| config | variable | omisión | qué hace un 0 hoy |
|---|---|---|---|
| `config/asistencia.php:8` | `ASISTENCIA_MARGEN_VENTANA_MIN` | 120 | sin margen: marcas fuera de la jornada exacta no cuentan (ausencias falsas) |
| `config/asistencia.php:14` | `ASISTENCIA_MAX_RANGO_DIAS` | 92 | solo se aceptan reportes de un día (422) |
| `config/camaras.php:26` | `CAMARAS_MAX_STREAMS` | 4 | tope 0: ningún stream de cámara se puede abrir |

- El repo tiene `app/Support/VariableDeEntorno.php` con `enteroPositivo(mixed $valor, int $porOmision): int` (si no lo
  tiene, agrégalo copiando el de `control-acceso-graneros/app/Support/VariableDeEntorno.php`, con sus tests).
- Test de configuración a seguir: `tests/Unit/ConfigEnvVaciaTest.php` (carga el archivo de config con el entorno
  manipulado).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Se reutiliza el helper `VariableDeEntorno` del repo.

## Tarea 1

- Test primero en `tests/Unit/ConfigEnvVaciaTest.php`: por cada variable de la tabla, con la variable ausente, `''`,
  `'0'`, `'-5'`, `'true'`, `'abc'` → vale su omisión; con `'45'` → 45.
- Arreglo: cada clave pasa a `VariableDeEntorno::enteroPositivo(env('<VAR>'), <omisión>)`; agrega el `use` del helper
  en el archivo de config si falta. Ninguna otra clave cambia.

Verificación (comando de tests del `CLAUDE.md` del repo, registrado tal cual):

```bash
bash "$S/verificar.sh" enteros-medios 1 --rojo '<comando de pest del repo> tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" enteros-medios 1 '<comando de pest del repo> tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" enteros-medios 1 '! git grep -nE "\(int\) ?\(?env\(" -- config/asistencia.php config/camaras.php'
```

Salida esperada: rojo exit ≠ 0 por aserción; verde exit 0; el `git grep` sin coincidencias (exit 0).

Commit: `fix(config): los enteros de entorno que quedaban con (int) env() tienen piso`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" enteros-medios final '<comando>'`, todos con exit 0: suite completa, PHPStan
y Pint con los comandos del `CLAUDE.md` del repo, más `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.
Una línea al CHANGELOG.

## Fuera de alcance

- `config/sentry.php`, `config/inertia.php` (configs publicados del vendor) y cualquier clave fuera de la tabla.
- Cambiar valores por omisión.

PLAN_LISTO
