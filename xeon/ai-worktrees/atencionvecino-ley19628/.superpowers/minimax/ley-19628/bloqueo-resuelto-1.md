# Bloqueos de la verificación final (las tareas 1 y 2 están hechas y commiteadas)

1. `phpstan` no existe en el repo (`./vendor/bin/phpstan` ausente; no figura en composer.json ni en el Makefile).
   El comando literal del plan sale 127. Imposible sin agregar una dependencia: fuera de alcance.
2. La primera verificación final (`git grep ... 'en conformidad con la Ley N° 21.719' ... CHANGELOG.md`) sale 1
   porque el texto del CHANGELOG que el propio plan manda insertar cita literalmente
   «en conformidad con la Ley N° 21.719» (CHANGELOG.md:8). El plan se contradice: o el grep excluye CHANGELOG.md
   o la entrada cambia la cita. No lo improvisé.


Resuelto por el arquitecto: plan corregido (barrido sin CHANGELOG.md; php -l en vez de PHPStan, que el repo no tiene) y re-sellado.
