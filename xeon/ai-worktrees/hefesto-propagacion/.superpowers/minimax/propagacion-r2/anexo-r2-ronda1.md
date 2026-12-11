# Anexo del arquitecto, propagacion-r2, ronda 1

- Aplica las dos correcciones de revision-1.md tal cual (solo tests: PublicadorEndurecidoTest.php y
  PublicadorEmpujaConLaCuentaTest.php). No toques código de producción, tests/Pest.php ni otros tests.
- Para fijar y restaurar las tres fuentes (`putenv`, `$_SERVER`, `$_ENV`), usa un único helper local en cada archivo
  (o el patrón que ya tiene PublicadorEndurecidoTest), con restauración en `finally`/`afterEach` y `unset` si el valor
  previo no existía.
- Después vuelve a registrar, copiando literalmente del plan, las verificaciones verdes (no las rojas) de la Tarea 4
  y de la Tarea 5. Todas, en el orden del plan.
- No registres nada de `## Verificación final`: Pint y lo demás los corre el arquitecto.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin atribución a la IA.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Si HEAD no está en `feature/propagacion`, escribe `bloqueo.md` y PARA.
