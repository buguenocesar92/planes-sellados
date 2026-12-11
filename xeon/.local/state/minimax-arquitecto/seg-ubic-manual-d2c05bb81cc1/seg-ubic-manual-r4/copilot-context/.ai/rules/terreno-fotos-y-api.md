---
paths:
  - 'app/Services/Terreno/**'
  - 'app/Http/Controllers/Api/**'
  - 'app/Http/Controllers/FotoPrivadaController.php'
  - 'routes/api.php'
  - 'config/sanctum.php'
  - 'config/filesystems.php'
---

# Terreno: autorizar ANTES de escribir, y tokens que caducan

## Nada se escribe en disco antes de comprobar el permiso

`resolver()` y `cerrarTurno()` guardaban la foto **antes** de comprobar que el incidente
fuera del turno y de aceptar la transición —y los comentarios de ambos afirmaban lo
contrario—. Medido: 120 peticiones por minuto de 6 MB son ~720 MB/min escritos en el disco
privado contra incidentes ajenos, **todos respondiendo 403**. Por eso
`FotoDeTerreno::decodificar()` está separado de `escribir()`. Al añadir cualquier subida:
decodificar, autorizar, y recién entonces escribir.

## El disco de respaldos no se publica

`serve => true` (default del scaffold) publicaba `GET|PUT /storage/{path}` sobre el disco de
los **respaldos**. No quedó expuesto solo porque el framework exige URL firmada al ser
privado: esa era la única barrera. Va `serve => false` en cualquier disco del que la app no
sirva archivos.

## Los tokens de la app de terreno caducan y llevan habilidades

`config/sanctum.php` **tiene que existir**: sin el archivo, `expiration => null` es el
default del framework y significa **nunca caduca** — teléfonos de terreno con acceso
indefinido. Las habilidades acotan qué puede hacer cada token. Candados:
`CaducidadDeTokensTest`, `AbilidadesTokenTerrenoTest`.

## Las comparaciones de token van con `hash_equals` y dejan registro

El token de cámaras compara en tiempo constante y anota los intentos. El IDOR de la API está
cerrado **por turno**, no por rol: un patrullero solo ve lo suyo mientras su turno está
abierto. Candados: `ApiPatrulleroTest`, `SoloPatrulleroConTurno`.

Ojo con Sanctum en tests: `RequestGuard` cachea el usuario resuelto, así que un test de IDOR
que reutiliza la petición puede pasar en falso. Fuerza una petición nueva por caso.

## Las subidas se validan por magic bytes, no por extensión

Y no se aceptan SVG: un SVG es un documento con scripts.
