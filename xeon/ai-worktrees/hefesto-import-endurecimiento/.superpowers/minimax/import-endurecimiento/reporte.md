# Reporte del constructor: import-endurecimiento

Rama `feature/import-endurecimiento`, sobre `8b19ff4`. Sin push, merge, stash ni cambio de rama.

## Commits (uno por tarea)

| Tarea | Commit | Asunto |
|---|---|---|
| 1 | `420fe7d` | los errores de esquema de data-py ya no repiten valores de lo que validan |
| 2 | `7a55fcd` | el validador del IR rechaza números no finitos y distingue el ancla de un `$` escapado |
| 3 | `048dbc4` | PuenteDataPy pierde `escanear()` y `sintetizar()` exige un IR objeto |
| 4 | `307183a` | la consola neutraliza el texto ajeno antes de imprimirlo y `--json` sale sin formatear |
| 5 | `0a69b58` | un origen hostil ya no amplifica ni tumba el escaneo de data-py |
| 6 | — | solo verificación; los escáneres no dieron hallazgos que corregir |

## Verificación

Cada tarea: rojo registrado con `--rojo` antes del código (los fallos coinciden con los que anuncia el
plan: `ImportError declared_names`; 8 fallos Python + 3 PHP; 2 fallos; 16 fallos; 11 fallos) y verde
después. Al cierre se repitieron TODAS las verificaciones de las tareas 1-5, en serie, sobre `0a69b58`:
todas `exit=0`.

Cierre (`final`): `pest --testsuite=Generador` verde (7393 aserciones, 162 s), `phpstan analyse` completo
`[OK] No errors`, `pint --test` `passed`, cadena de data-py (sync, ruff, format, mypy, bandit, pytest)
verde, `red-team-fuzzer .` 0 ALTO / 0 MEDIO, `universal-pattern-detector --with-semgrep .` 0 ALTO /
0 MEDIO / 75 BAJO (olores de diseño en archivos que ya existían; salida 0). Los escáneres quedaron
registrados también como tarea 6.

## Lo que NO salió como dice el plan

**1. `./vendor/bin/phpstan analyse --memory-limit=2G generador/Importador` (tareas 2 y 3) y `… generador`
(tarea 4) no pueden dar `[OK] No errors`.** Sale 1 con un único error que no es del código:

```
Ignored error pattern #(Inertia\\(Inertia|Response|Middleware)|Tighten\\Ziggy\\Ziggy)# (class.notFound)
in path …/presets/inertia-react/archivos/app/* was not matched in reported errors.
```

Es `phpstan.neon`: al analizar solo un subdirectorio, ese patrón ignorado no calza con nada y PHPStan lo
informa. Comprobado que no depende de este carril: el mismo comando sobre `generador/Consola` daba el
mismo error antes de tocar ese directorio. `phpstan.neon` está fuera de alcance, así que no se tocó.

- Quedó **un bloque en rojo** en `verificacion.txt`: `tarea=2 rojo=0 exit=1` con ese comando. No lo
  retiré ni lo repetí: el comando sigue en el plan y su salida es la real. La compuerta de entrega lo va
  a ver como par en rojo; decidir si se retira (`VERIFICAR-RETIRADO`) o se corrige el plan es del
  arquitecto.
- En su lugar, en las tareas 2, 3 y 4 registré el análisis completo
  (`./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`), que cubre esos directorios:
  `[OK] No errors` las tres veces. El pre-commit además corrió PHPStan sobre cada archivo PHP tocado.

**2. Una línea en blanco añadida a un test pegado.** En el bloque de la tarea 2 para
`test_importer_ir_validation.py`, entre `test_compiled_pattern_distingue_el_ancla_de_un_dolar_escapado` y
el `@pytest.mark.parametrize` siguiente el plan trae una sola línea en blanco; `ruff format --check`
(verificación de la misma tarea) exige dos. Añadí esa línea en blanco. Ningún otro carácter de ningún
test del plan cambió.

**3. Nota de README.** La frase de la tarea 1 va al final de la viñeta **Errores**, partida en líneas
de ~80 columnas como el resto del archivo; `resumen_excesivo` (tarea 5) va al final de la lista de errores
de `import-scan`.

## Observaciones

- Rojo de la tarea 2: además del caso `^a\\$` con salto final que cita el plan, falla el de cuatro
  barras (`^a\\\\$`); mismo defecto, mismo arreglo.
- Pest informa «warnings» en cada corrida (933 en la suite completa) y 1 «risky»: ya estaban, no hay
  ningún test fallido y las salidas son 0. No los investigué: fuera de alcance.
- La comprobación adicional de la tarea 3 («`ComandoImportTest` sigue verde») quedó registrada como
  comando propio de la tarea 3.
- uv usó `UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/_venvs/import-endurecimiento`; no se creó
  `data-py/.venv`. No se usó Docker.
