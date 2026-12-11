# `--shared`: cablear el proyecto al paquete compartido de su entidad

Qué hace la bandera `--shared` del generador, qué reescribe el script, y por qué es obligatoria.
Todo lo de acá sale de `tools/usar-paquete-compartido.php`; si el script cambia, este documento
cambia con él.

```bash
./scaffold new "Nuevo Sistema" --shared=hefesto
./scaffold new "Prueba" /tmp --shared=hefesto --repos-locales --no-up --no-git --no-assets
```

Internamente: `php tools/usar-paquete-compartido.php <destino> hefesto`.

## Por qué no hay valor por defecto

`--shared` dice **a qué entidad pertenece el proyecto**. Hoy el scaffold genera una sola
entidad, `hefesto`, y aun así no hay default a propósito: sumar otra entidad tiene que ser una
decisión escrita (su paquete, su repositorio y su paleta en el script), no un valor por omisión
que mezcle los paquetes y la marca de una dentro de otra.

Sin `--shared`, el generador muere antes de copiar nada, enumerando los valores válidos.
Una entidad desconocida también: STDERR + `exit(1)`.

(Contraste deliberado: `--frontend` **sí** tiene default —`livewire`—, porque el stack de la
interfaz no le cambia el dueño a nada. Ver [`docs/FRONTEND-INERTIA-REACT.md`](FRONTEND-INERTIA-REACT.md).)

## La entidad `hefesto`

| | `--shared=hefesto` |
|---|---|
| Paquete | `hefesto/laravel-shared` (y `hefesto/laravel-ui`, que ya exige `composer.json`) |
| Constraint declarado | `^0.1` |
| Origen | repositorio VCS `https://github.com/buguenocesar92/hefesto-laravel-shared`, **privado**: `composer install` exige un token de lectura |
| Clases migradas | 3 |
| Paleta de la landing y la consola | `hefesto` en `tools/paletas-de-entidad.php` (tokens de marca de hefesto-ui) |
| Tipo de entidad (`config/sitio.php`) | `empresa` → JSON-LD `Organization` |

## Qué clases deja de tener el proyecto (y de dónde las toma)

| Clase local | `hefesto` |
|---|---|
| `App\Helpers\RutHelper` | `Hefesto\Shared\RutHelper` |
| `App\Rules\RutValido` | `Hefesto\Shared\RutValido` |
| `App\Support\Coordenadas` | `Hefesto\Shared\Coordenadas` |

Todo lo demás (el resolver de personas y su DTO, `EncryptedSeguro`, el onboarding) se queda en
`app/`: `hefesto/laravel-shared` no lo trae. El mapeo vive en una tabla del script y no en una
regla mecánica porque cada paquete tiene su propio layout.

## Qué hace el script, paso a paso

1. **Valida el destino** (tiene que ser un directorio existente) y la entidad. Si algo falla,
   STDERR + `exit(1)` **antes** de tocar un solo archivo.
2. **Reescribe las referencias** en todos los `.php` del proyecto, saltando `vendor`,
   `node_modules`, `.git` y `storage`, y saltando los archivos que va a borrar.
3. **Borra sólo los archivos migrados**, nunca la carpeta completa: `app/Support/Geocoder.php`
   sobrevive aunque `app/Support/Coordenadas.php` se vaya.
4. **Elimina las carpetas que quedaron vacías** (`app/Helpers`, `app/Rules`, `app/Support`).
5. **Poda del README el árbol «Estructura del Scaffold»**: quita las hojas que acaba de borrar
   y las carpetas que quedan sin hijos por esa poda, y redibuja los conectores. Hace falta
   porque `tests/Feature/EstructuraDelReadmeTest` **viaja** al proyecto generado y comprueba
   que cada hoja del árbol exista en disco: sin este paso, todo proyecto nacía con esa suite en
   rojo por `app/Helpers/RutHelper.php`. Si el README no tiene el bloque, el script muere
   (STDERR + `exit(1)`) en vez de entregar un proyecto que falla en su primer `make test`.
6. **Pinta la landing** con la paleta de la entidad (`resources/css/sitio.css`, entre los
   marcadores `PRIMITIVOS-DE-LA-ENTIDAD`) y fija `entidad.tipo` en `config/sitio.php`.
7. **Declara la dependencia** en `composer.json`: el paquete con su constraint **y su entrada en
   `repositories` de tipo `vcs`** (si no estaba ya declarada). Sin la segunda, Composer responde
   «could not be found in any version» —que suena a nombre mal escrito y manda a buscar por el
   lado equivocado— y el proyecto recién generado no arranca.

Al terminar informa a STDOUT cuántos archivos reescribió, cuántas copias locales borró, cuántas
líneas podó del árbol del README y qué paquete quedó requerido.

## `--repos-locales`: generar y probar sin token

Los repositorios `buguenocesar92/hefesto-laravel-*` son privados. Para generar y probar en el
equipo de desarrollo sin token ni red hacia GitHub, `--repos-locales[=DIR]` corre además
`tools/repos-locales.php`: cada repositorio VCS de un paquete `hefesto/*` (y sus dependencias
entre paquetes) pasa a ser un repositorio `path` hacia `DIR/hefesto-laravel-<x>` —por omisión,
el padre del scaffold—, con la versión fijada en `0.1.0` para que `^0.1` siga resolviendo y
`symlink: false` para que `vendor/` funcione dentro de un contenedor que sólo monta el proyecto.
Después sincroniza `composer.lock` con esas copias (`composer update hefesto/* --lock`).

**Nunca para un proyecto que se va a desplegar**: un `composer.json` con rutas locales no se
construye en otro equipo.

## Deriva de versiones: el candado

El constraint del script y el de `composer.json` en la raíz **tienen que subir en el mismo
commit**. Declarar acá una versión más vieja no rompe nada por sí solo —Composer se queda con la
más restrictiva—, pero **miente sobre qué versión pide este cableado**.

`VersionDelPaqueteCompartidoTest` existe exactamente para detectar eso. Si falla, la respuesta
no es ajustar el test: es alinear el número.

## Por qué es PHP y no `sed`

Los namespaces llevan backslashes. El doble escape entre bash y las expresiones regulares es una
fuente segura de errores **silenciosos**: la reescritura «funciona» y deja referencias rotas que
sólo aparecen al ejecutar. En PHP es `str_replace` sobre cadenas literales y no hay escape que
se pueda equivocar.
