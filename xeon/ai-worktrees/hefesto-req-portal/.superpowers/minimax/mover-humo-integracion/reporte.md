# Reporte: mover-humo-integracion

Commit: `60faac8` (local, rama feature/req-portal). Sin push, sin merge.

## Hecho
- `humo.sh` de req-integracion-anon → `presets/modulos/requerimientos/scripts/humo-anonimizador.sh` (git mv).
- `humo.sh` de req-integracion-chunk → `presets/modulos/requerimientos/scripts/humo-anonimizador-trozos.sh` (git mv).
- En ambos: `W` con cuatro niveles y `# Uso:` con la ruta nueva. Nada más cambió en los scripts.
- Los dos tests citan la ruta nueva en `markTestSkipped`.
- Verificaciones 1–6 y la de `.superpowers/` en el diff contra origin/develop: en verde (ver verificacion.txt).
- Final: red-team-fuzzer 0 ALTO / 0 MEDIO; universal-pattern-detector 0 ALTO / 0 MEDIO / 22 BAJO (heurísticas sobre el diff completo de la rama, no sobre esta tarea; no se aplicó ninguna); árbol sin cambios trackeados.

## Desviaciones y puntos abiertos
1. **Dependencia que sigue en `.superpowers/`.** El plan dice «nada más cambia», así que `$D` en ambos scripts sigue apuntando a `.superpowers/minimax/req-integracion-*`. Dos consecuencias:
   - `bash "$D/pest.sh"` llama a `pest.sh`, que está en `.gitignore` (`.superpowers/`) y no viaja con el repo. En un checkout limpio el script falla en esa línea.
   - `> "$D/humo.env"` escribe en ese directorio; si no existe, falla antes.
   En este worktree funciona porque los archivos siguen en disco. Sacar la dependencia exige cambiar `D` y `pest.sh` (fuera del alcance del plan). Decisión para el arquitecto.
2. **Código de salida del rojo.** El plan espera `exit 1` en el rojo. Con `verificar.sh --rojo`, un comando que falla devuelve 0 (es el comportamiento correcto del protocolo). El comando en sí salió 1 (el archivo no existía), que es lo que el plan quería decir.
3. **No se ejecutaron los scripts** (docker prohibido en este equipo). Solo `bash -n`.
4. **Pest no corrido** sobre los dos tests: el plan pide `php -l`. Ambos archivos pasan `php -l`; en este entorno los tests se marcarían como skipped sin las variables del humo.
