# Reporte u3-correcciones-r2

- Tareas 1-3: ya construidas en el slug viejo; en r2 solo verificación liviana (diff literal + `php -l` + ancestro), exit 0.
- Tarea 4 (commit `51e929bb`): `bootstrap/app.php` pasa a `max_age=0;s_maxage=300;etag` con el porqué y el costo en el
  comentario; docblock de `PortadaController` corregido (ya no dice que no consulta la base); `.ai/rules/sitio-publico.md`
  actualizado; `CacheDeLaPortadaTest` copiado literal de la aceptación. Verde liviano exit 0.
- Final: 1 y 1b (aceptaciones intactas e idénticas) exit 0; red-team-fuzzer exit 0 (solo avisos MEDIOS, entre ellos el
  JSON-LD de `seo.blade.php:51`, ya escapado con JSON_HEX_*); universal-pattern-detector exit 0 (sugerencias de patrón,
  no se siguen: el plan decidió que no amerita).
- Final 4 (`! grep CARGA_MAX verificacion.txt`) devuelve 1 por una autocoincidencia: el propio comando queda escrito en la
  cabecera `### VERIFICAR inicio` y la coincide. No hay ningún `CARGA_MAX_*` real en el archivo. El arquitecto debe
  revisarlo con un patrón que no se autocite.
- No se corrió: docker, pest, suite, PHPStan completo (los verifica el CI del PR). Final 5 es del arquitecto.
- Nota: `anexo-reglas-20261202.md` aparece modificado en el árbol desde antes de esta corrida; no lo toqué.
