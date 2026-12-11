# Bloqueo: Tarea 1 (Composer #185) choca con tests candado del repo

La verificación 3 (`comparar-unit.sh`) da rojo: **6 fallos nuevos** (11 failed, 174 passed; la base tiene 5 failed y 180 passed).
No se puede cumplir a la vez «filament-shield >= 4.3.1 y muni-mfa >= 1.26.3» y «sin fallos nuevos». Los tests están
fuera del alcance.

## 1. filament-shield 4.2.0 -> 4.3.1: ROMPE el panel (no es solo un test)
- Fallan 5 tests de `tests/Unit/PinDeFilamentShieldTest.php`: exigen `~4.2.0` y la 4.2.0 instalada.
- La cabecera del test explica que la 4.3.1 responde 500 en el panel de roles y cambia las claves de permisos sin migración.
- Comprobado en el código de la 4.3.1 instalada: `config/filament-shield.php:56-57` usa `separator '_'` y `case 'snake'`;
  `src/FilamentShield.php:222-232` lanza `InvalidArgumentException` con esa combinación. `buildPermissionKey()` (línea 242)
  la valida ANTES de mirar `buildPermissionKeyUsing` (el repo no lo usa en `app/` ni en `config/`).
  No reproduje el 500 en un navegador.
- Es zona de autorización. El plan clasificó este salto como aplicable, y no lo es.

## 2. muni-graneros/laravel-muni-mfa 1.26.2 -> 1.26.3: test que fija la versión exacta
- `tests/Unit/MfaVersion1262Test.php`, segundo `it`: exige `v1.26.2` y referencia `ccd1cd3` en el lock.
  El primer `it` (>= 1.26.2) pasa. No encontré indicio de que la 1.26.3 rompa algo (no revisé su diff).

## Propuesta para el arquitecto (replan)
- A (recomendada): dejar shield en 4.2.0. Quitar de la lista del `update` y del punto 4 `bezhansalleh/filament-shield`,
  no tocar `composer.json` y añadir `--with=bezhansalleh/filament-shield:~4.2.0`. El PR #185 no se debe fusionar tal cual.
  Para mfa, elegir: excluirlo también (`--with=muni-graneros/laravel-muni-mfa:1.26.2`), o autorizar que se actualice
  `MfaVersion1262Test` a la 1.26.3 con su referencia.
- No comprobé si Filament 5.12.0 y el resto quedan en verde con shield 4.2.0: lo dirá la verificación 3 del reintento.

## Verificaciones del intento (en verificacion.txt)
1 audit: 0 · 2 validate: 0 · 3 comparar-unit: 1 (rojo) · 4 sin-mayores: 0 (48 cambios, 0 saltos mayores;
muni-ui 0.21.0 y spatie/laravel-permission 7.4.2).

Aviso sobre `comparar-unit.sh`: `comm` avisa «no está en orden ordenado» (sort y comm no coinciden en el orden). Su lista
de «nuevos» incluyó los 5 fallos previos de `CredencialesDeDesarrolloTest`. Comparado otra vez con `LC_ALL=C`, los nuevos
son solo los 6 de arriba. Tal como está, el script podría dar un rojo falso aunque no haya fallos nuevos.

## Estado
Sin commits. `composer.json`, `composer.lock` y `vendor/` devueltos a la base. El intento quedó en
`intento-tarea1.patch` (no aplicarlo tal cual). No se registraron las verificaciones `final`.
