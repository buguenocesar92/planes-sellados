# Bloqueo: el paso 0b de la Tarea 2 no se puede cumplir tal como está escrito

## Qué falla

El paso 0b de la Tarea 2 dice, literalmente:

```bash
d="$(git -c core.fsmonitor=false diff -U0 HEAD -- tests/Generador/ObsidianSyncTest.php tests/Generador/ObsidianSyncEscritorTest.php tests/Generador/ObsidianSyncClasificadorTest.php tests/Generador/AegisFactoryTest.php | grep -E "^[-+][^-+]")"; test -n "$d" && ! printf "%s\n" "$d" | grep -qE "JSON_THROW_ON_ERROR|file_get_contents|obsContenido|@param|@var" && test "$(printf "%s\n" "$d" | grep -c "@return")" = "$(printf "%s\n" "$d" | grep -E "@return" | grep -cE "Dueños|duenos|Duenos")"
```

Sale **1** (queda registrado en `verificacion.txt`: bloque `tarea=2 rojo=0 exit=1`, el primero de los dos del
paso 0b). El único patrón que casa es `file_get_contents`:

| patrón | coincidencias en el diff |
|---|---|
| `JSON_THROW_ON_ERROR` | 0 |
| **`file_get_contents`** | **8** (4 líneas quitadas + 4 agregadas) |
| `obsContenido` | 0 |
| `@param` | 0 |
| `@var` | 0 |

Las otras dos partes del control (el diff no vacío y el conteo de `@return`) sí se cumplen.

## Por qué es imposible cumplirlo

El patrón `file_get_contents` no puede quedar fuera del diff, porque las **cuatro** líneas del diff que lo
contienen son exactamente las cuatro que la propia Tarea 2 obliga a cambiar:

```
tests/Generador/ObsidianSyncTest.php
    $seg = file_get_contents($eco['boveda'].'/02-Muni-Graneros/seguridad-graneros.md');   (en dos tests)
    $cas = file_get_contents($eco['boveda'].'/02-Muni-Graneros/cas-graneros.md');
    $muni = file_get_contents("{$mocs}/MOC-MUNI-GRANEROS.md");
```

En este repo, el literal de la carpeta y del MOC del dominio Muni sólo existe dentro de esas llamadas a
`file_get_contents`. Y el guardián de la Tarea 1 (`tests/Generador/SinNombresDeOtraEntidadTest.php`, ya commiteado
en `b80a4c88`) falla si esa palabra sobrevive en **cualquier** archivo versionado: la carpeta y el MOC tienen que
tomarse de `Dominio::Muni->carpeta()` / `->moc()` (regla 1 de la Tarea 2), no pueden quedar como literal.

O sea, el paso 0b exige a la vez:

- (a) que ningún literal de la otra entidad sobreviva en los tests — de otro modo el guardián de la Tarea 1 falla; y
- (b) que ninguna línea con `file_get_contents` aparezca en el diff — porque el patrón la prohíbe.

Son incompatibles: (a) obliga a modificar esas cuatro líneas, y modificarlas las mete en el diff como `-` y `+`.
No hay forma de cambiar el argumento de una llamada sin que la línea aparezca en el diff.

## La lectura que sí se puede cumplir

El texto del propio plan enuncia el control como «el diff **no agrega ni quita** `file_get_contents`»: eso es un
control de **balance**, no de presencia. Con esa lectura el paso se cumple sin tocar nada:

- se quitan 4 llamadas y se agregan 4: **ninguna llamada se agregó ni se quitó**; lo único que cambió fue el
  argumento (la ruta), que es precisamente el reemplazo que pide la Tarea 2;
- el resto del control queda intacto: ni `JSON_THROW_ON_ERROR`, ni `obsContenido`, ni `@param`, ni `@var`, y las
  únicas `@return` nuevas son las de `obsDuenos()` y `escDuenos()`.

## Lo que se hizo

1. Se revirtieron los **arreglos ajenos al reemplazo** que dejó r1 sin commitear (que era el objetivo real del
   paso 0b): el helper `obsContenido()`, los `JSON_THROW_ON_ERROR` y los `@param`/`@return` agregados a
   `obsGit()` y `obsSync()`. El diff de los cuatro archivos quedó limitado al reemplazo de la tabla y al helper
   `obsDuenos()`/`escDuenos()`.
2. Se registró el comando **literal** del plan (sale 1) y, aparte, el comando que expresa la intención (sale 0).
   Los dos bloques están en `verificacion.txt`, en orden.

## Arreglo mínimo propuesto para el plan

Sacar `file_get_contents` del patrón y reemplazar esa parte por la comprobación de balance:

```bash
d="$(git -c core.fsmonitor=false diff -U0 HEAD -- tests/Generador/ObsidianSyncTest.php tests/Generador/ObsidianSyncEscritorTest.php tests/Generador/ObsidianSyncClasificadorTest.php tests/Generador/AegisFactoryTest.php | grep -E "^[-+][^-+]")"; test -n "$d" && ! printf "%s\n" "$d" | grep -qE "JSON_THROW_ON_ERROR|obsContenido|@param|@var" && test "$(printf "%s\n" "$d" | grep -c "^-.*file_get_contents")" = "$(printf "%s\n" "$d" | grep -c "^+.*file_get_contents")" && test "$(printf "%s\n" "$d" | grep -c "@return")" = "$(printf "%s\n" "$d" | grep -E "@return" | grep -cE "Dueños|duenos|Duenos")"
```

Con ese cambio, el paso 0b pasa con 0 y el resto de la Tarea 2 no se toca: ya está commiteada en `a1521d87` y
todas sus verificaciones están en verde.

## Notas de entorno

- `vendor/` estaba instalado y el proceso corre con uid 1000: las precondiciones del plan se cumplen.
- No se usó Docker (el plan no lo pide) ni `composer`, `gh`, `push` ni red.
