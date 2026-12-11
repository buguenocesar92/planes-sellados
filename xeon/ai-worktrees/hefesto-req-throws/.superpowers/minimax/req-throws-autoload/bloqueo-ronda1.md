# Bloqueo: la verificación de la Tarea 2 contradice el test literal de la Tarea 1

Comando del plan (Tarea 2):
`bash $S/verificar.sh req-throws-autoload 2 '! command grep -rn -e "->throws(" tests/Generador/Modulos/Requerimientos/'`
→ `### VERIFICAR fin tarea=2 rojo=0 exit=1`

No quedan llamadas `->throws(` en el código de los tests. El grep encuentra dos COMENTARIOS:

- `tests/Generador/Modulos/Requerimientos/AutoloadDelModuloTest.php:9`:
  `// Lo mismo que hace `->throws(X::class)` de Pest al registrar un test:`
  Es texto literal que el plan dicta en la Tarea 1 («Archivo nuevo» con el bloque PHP completo).
- `tests/Generador/Modulos/Requerimientos/Arranque.php:31`:
  `// Un cargador propio, antepuesto, y no el de Composer: `->throws(X::class)``
  Comentario copiado de comun (374228d3), que el plan pide imitar («igual que 374228d3»).

El segundo podría reescribirse sin ese literal, pero el primero no sin desviarse del test dictado
por el plan. No improviso: o se ajusta el comando de verificación para buscar solo llamadas
(por ejemplo `'! command grep -rnE "^\s*\}\)->throws\(" tests/Generador/Modulos/Requerimientos/'`),
o el plan autoriza reescribir ambos comentarios (p. ej. «el `throws` encadenado de Pest»).

Estado: Tarea 1 commiteada (5c2fc1e1); Tarea 2 commiteada con los cambios exactos del plan
(`php -l` verde, exit 0). No se corrió la verificación final.
