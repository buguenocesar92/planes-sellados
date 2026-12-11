# Decisión del arquitecto (4-dic): el verde de Requerimientos con sqlite era un error del plan

El verde `rescate-dev-req` (Pest de `tests/Generador/Modulos/Requerimientos` con `DB_CONNECTION=sqlite`) cayó: 30
fallos, todos con `QueryException: no such function: REGEXP_REPLACE` al crear la tabla `personas`, que tiene una
columna generada con `REGEXP_REPLACE`. Esos tests necesitan MariaDB o PostgreSQL, y así corren en el CI de develop
(job «Pint + Pest», que los pasó en #213). No es un defecto del merge: el cuarto verde ya probó que esos archivos son
byte a byte los de develop.

El error es del arquitecto: agregué ese verde por la crítica de Codex sin comprobar que la suite corre en sqlite.
Decisión: ese verde no cuenta. Su entrada fallida queda en `verificacion.txt`, que es de solo anexar. Los otros 9
verdes se corren, con tarea `1` y con `final`, con su comando literal. El final remoto exige «Pint + Pest» en pass,
y ahí corren con base de datos real.
