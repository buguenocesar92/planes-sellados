# seguridad-graneros — anonimizar-ubicacion (2026-11-27)

Rama local `bugfix/claude-anonimizar-ubicacion-20261127` (desde 869fffbb), HEAD ee1446c5, sin push.
`Persona::anonimizar()` ahora redondea a 3 decimales la posición del afectado (origen_ubicacion=afectado, origen≠cámara),
papelera incluida, dentro de su transacción, con la misma regla que `incidentes:anonimizar-denunciantes`, extraída a
`Incidente::redondearPosicionDelAfectado(Builder)`. `direccion` sin tocar.
Verificación: rojo 7 fallos → verde PersonaTitularDeDatos+AnonimizarDenunciantes 77, DocumentacionAlDia 8, PHPStan 8 y
pint en verde, escáneres 0 altos. Revisión Opus ronda 2: APROBADO.
Diferencias pendientes (no corregidas): calle_id de cámara (anonimizar lo borra, el comando lo conserva); enlaces de
ubicación de los incidentes de la persona no se purgan en anonimizar.
