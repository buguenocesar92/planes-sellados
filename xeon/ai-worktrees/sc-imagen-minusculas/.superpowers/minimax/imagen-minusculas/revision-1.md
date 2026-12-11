## Resultado de la revisión (ronda 1)

Lo implementado cumple el plan sellado. No hay ítems de CAMBIOS.

**Workflow (`.github/workflows/desplegar.yml`)**
- `IMAGEN` ya no está en el `env:` global. Ahí solo queda `SHA`.
- `IMAGEN` tampoco está en el `env:` del paso «Desplegar y verificar».
- Los jobs `construir` y `desplegar` tienen un paso nuevo en el índice 0, «Nombre de la imagen en minúsculas». Lleva `shell: bash`, no tiene `if:` ni `working-directory` y su `run` es `echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"`, igual que en el plan.
- Revisé todos los usos de `IMAGEN`: los de `construir` están en sus líneas 129-169 y los de `desplegar` en su script, de la 259 a la 445. Todos están en pasos posteriores dentro del mismo job, y ningún `env:` de job o de paso tapa la variable.
- Seguridad: el valor sale de la variable de entorno del runner. No se interpola `${{ }}` dentro de `run:`, así que no hay riesgo de inyección. Tampoco hay secretos nuevos.

**Tests**
- `tests/Unit/ImagenEnMinusculasTest.php` es idéntico al del plan. La única diferencia es una línea en blanco que agregó Pint.
- El rojo está registrado con los 4 tests fallando por los motivos que el plan anticipaba.
- `DespliegueEsperaAlCiTest.php:90` pasó de exigir índice 0 a índice 1, pero ahora además exige que el índice 0 sea el paso de minúsculas. La aserción queda más estricta, no más débil.
- `WorkflowDeDespliegueTest.php:91,110` ahora busca el paso por nombre en vez de por posición, con una comprobación de que exista. Sigue revisando el mismo script y el mismo `env:`, y la compuerta de `APLICAR_MIGRACIONES` sigue cubierta.
- Las dos modificaciones están explicadas en `reporte.md`, como pedía el plan.

**Verificaciones (comparadas con el diff)**
- Los tests que leen workflows: la primera corrida dio 2 fallos de posición, que se corrigieron, y al repetir el mismo comando pasaron los 80. `tests/Unit` completo pasó los 189.
- `pint --test` pasó.
- `red-team-fuzzer` y `universal-pattern-detector` salieron en 0.

**Lo único que hay que tener a la vista**
- El auxiliar `actionlint-sin-nuevos.sh` salió primero con código 124 (se agotó el tiempo) y luego con 0. Entre una corrida y otra, MiniMax modificó el auxiliar: ahora corre actionlint con la integración de shellcheck apagada (`-shellcheck=`) y pasa shellcheck por separado sobre cada `run:` de las dos versiones, comparando contra develop. Lo leí y sigue detectando quejas nuevas en las dos partes. El auxiliar no está en el commit. No lo cuento como bloqueo, pero es un cambio a una herramienta de verificación hecho por el constructor.
- `universal-pattern-detector` dice «0 archivos analizados». Su resultado no aporta evidencia sobre este diff.
- No se corrió la suite completa con base de datos porque no hay Docker. Queda pendiente para el CI de GitHub.
- Fuera de alcance: no verifiqué si otros workflows del repo arman nombres de imagen con `github.repository` sin pasarlo a minúsculas.

VEREDICTO: APROBADO
