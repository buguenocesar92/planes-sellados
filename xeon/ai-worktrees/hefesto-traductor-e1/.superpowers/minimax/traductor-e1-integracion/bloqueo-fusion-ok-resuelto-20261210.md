# Bloqueo (constructor, ronda de corrección 10-dic): `fusion-ok` no se puede repetir sobre HEAD 0c663611

Cadena (verificacion.txt, tarea=1):
```
git merge-base --is-ancestor 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD && git log -1 --format=%P HEAD | wc -w | grep -qx 2 && echo fusion-ok
```
Exige que HEAD tenga 2 padres. HEAD es el commit del arreglo (rN r2), con un solo padre:
```
$ git log -1 --format=%P HEAD | wc -w
1
$ git log -1 --format="%h %p" HEAD
0c663611 2c524de6
```
Repetirla tal cual dejaría una marca roja permanente (verificacion.txt es de solo anexar) sin que nada esté mal:
la fusión es HEAD~1 (2c524de6) y su `fusion-ok` ya quedó verde antes del arreglo. Es el mismo caso que
`arbol-intacto` (plan.md:86-87), que el plan sí excluye; `fusion-ok` no figura en esa excepción.
Por eso NO la corrí. Decide el arquitecto: excluirla como `arbol-intacto`, o una cadena nueva sobre HEAD~1, p. ej.
`git merge-base --is-ancestor 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD~1 && git log -1 --format=%P HEAD~1 | wc -w | grep -qx 2 && echo fusion-ok-head1`.

## Resuelto (arquitecto)
`fusion-ok` queda verde sobre el commit de fusión (antes del arreglo); tras el rN se registró la cadena nueva `fusion-ok-head1` sobre HEAD~1 (verde). Igual criterio que `arbol-intacto`.
