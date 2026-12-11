# ferias-api-graneros — `api-forasteros`

**Fecha:** 2026-11-06 · **Rama:** `feature/claude-api-forasteros-20261106` · **Base:** `742987a`
**Estado:** aprobado por el arquitecto (Codex, veredicto APROBADO). Sin push, merge ni
despliegue: el plan los deja fuera de alcance.

## Qué se implemented

Inscripción pública **solo para personas que no viven en Graneros**: la comuna de origen se
valida en el servidor contra la lista oficial de 346 comunas de SUBDERE, Graneros se rechaza
con un código propio y la procedencia la fija siempre el servidor («Otra Comuna»).

| Pieza | Dónde |
|---|---|
| Lista oficial de comunas (CUT + nombre) y huella | `resources/data/comunas-chile.json`, `app/Ferias/ComunasChile.php` |
| Comuna obligatoria, nombre oficial, Graneros rechazado, procedencia fija | `app/Ferias/NormalizadorInscripcion.php` |
| HTTP 422 con `comuna_no_permitida` o `validacion` | `app/Http/Controllers/Ferias/InscripcionController.php` |
| Contrato byte a byte con el formulario del front | `tests/Unit/Ferias/ComunasChileTest.php` |

## Commits

- `5efc144` lista oficial de comunas · `a579081` normalizador · `41115b8` controlador y pruebas
  · `1d86b17` JSON alineado con el front · `9cf322e` datos de prueba · `1a8710d`/`a960d73`
  pruebas nuevas · `9f66b8d` docblock del variádico (Re-plan v2).

## Verificación (en `.superpowers/minimax/api-forasteros/verificacion.txt`)

- Suite: **234 passed, 7 skipped, 0 fallos** (`tests/Feature/Ferias tests/Unit/Ferias
  tests/Feature/Sanctum`).
- **PHPStan nivel 8 completo: `[OK] No errors`** (PHP 8.5.12, la misma imagen del stack).
- **Pint**: 386 archivos sin nada pendiente.
- Escáneres: `red-team-fuzzer` 0 ALTO/0 MEDIO; `universal-pattern-detector --with-semgrep`
  0 ALTO/0 MEDIO (17 BAJO preexistentes).
- Contrato con el front: `cmp -s` → `JSON_BYTE_A_BYTE_OK`; huellas API y front iguales
  (`bfa7eee1…de4`).

## Lo que quedó fuera

El formulario y el panel del repo venta-puestos, las inscripciones ya guardadas, el catálogo
de procedencias, el aviso de privacidad, las rutas de venta/panel y el geocodificador. El
front ya tiene su copia de la lista de comunas: si cambia la API, hay que volver a alinear
el JSON.

## Una nota

`app/Ferias/UsuarioOperativo.php` difiere de la base en la línea que el Re-plan v2 autorizó
(`@param list<string> $roles` → `@param string ...$roles`), porque con el docblock original
PHPStan nivel 8 fallaba con un error heredado. No se tocó `phpstan.neon` ni se añadieron
`ignoreErrors`.
