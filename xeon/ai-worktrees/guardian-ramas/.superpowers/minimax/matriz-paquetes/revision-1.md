Revisión terminada (ronda 1): la implementación cumple casi todo el plan, pero hay dos defectos de corrección y un hueco de cobertura, así que el veredicto es CAMBIOS. No ejecuté nada; lo que sigue sale de leer el plan, el diff, los archivos y `verificacion.txt`.

## Cambios pedidos

1. **`matriz-paquetes:108` — `repo_de_url` acepta hosts que no son GitHub.**
   - Qué está mal: el sufijo `([.-][A-Za-z0-9]+)*` deja pasar `git@github.evil.com:muni-graneros/x.git` y `git@github.io:…`, cuando el contrato dice «otro host → 1». El plan traía una contradicción (su regex rechazaba `git@github.com:`, que su propio test exige), pero la ampliación quedó más abierta de lo necesario.
   - Alcance real: no hay SSRF, porque el destino siempre es la API vía `gh`. El efecto es que un checkout con origin en otro host se atribuye a la cuenta de la entidad.
   - Corrección: dejar la forma canónica como alternativa literal y el alias solo con guion, manteniendo los índices del plan (owner = `BASH_REMATCH[3]`, repo = `BASH_REMATCH[4]`):
     `re='^(https://github\.com/|ssh://git@github\.com/|git@github\.com:|git@github(-[A-Za-z0-9]+)*:)([A-Za-z0-9-]{1,39})/([A-Za-z0-9._-]{1,100})$'`
   - Ajustar el comentario de `matriz-paquetes:103-104`.
   - En `tests/matriz-paquetes.bats:128-130`, agregar a la lista de rechazos `git@github.evil.com:muni-graneros/x.git` y `git@github.io:muni-graneros/x.git`.

2. **`matriz-paquetes:279` (y `:293`) — `--menores 08` o `09` pasa la validación y apaga los avisos por menores.**
   - Qué está mal: `[[ "$MENORES" -gt 99 ]]` interpreta `08` como octal inválido, da error aritmético y devuelve distinto de 0, así que el valor se acepta sin normalizar. Después `(( menores > MENORES ))` en `:441` falla en cada fila, `marca` queda en 0 y ningún atraso menor se avisa; el encabezado dice «más de 08 menores».
   - Mismo patrón con desbordamiento: un número de 20 dígitos puede envolver a un valor ≤ 99 y pasar.
   - Corrección en `:279`:
     `if [[ ! "$MENORES" =~ ^[0-9]{1,9}$ ]] || (( 10#$MENORES > 99 )); then error "menores inválido: $MENORES"; exit 2; fi`
     y a continuación `MENORES=$((10#$MENORES))`.
   - Corrección en `:293`: mismo tratamiento para `MATRIZ_GH_TIMEOUT` (`^[0-9]{1,9}$`, comparar con `10#`, normalizar con `$((10#…))`).
   - Tests nuevos en `tests/matriz-paquetes.bats`:
     - con `mundo_muni`, `--menores 08` sale 0, stdout contiene `aviso: más de 8 menores o cualquier mayor` y `Atrasos con aviso: 1`, y stderr no contiene `value too great`;
     - `--menores 18446744073709551617` sale 2 con `menores inválido`.

3. **`matriz-paquetes:474-497` — el fallo de escritura del reporte no tiene test.**
   - Qué está mal: el paso 9 del plan fija que si falla la escritura sale `error: no se pudo escribir el reporte: <ruta>`, se sigue con el aviso y la salida final es 1. Ningún test recorre esa rama.
   - Test a agregar: con `mundo_muni`, crear `$MATRIZ_REPORTES` como archivo regular (`: > "$MATRIZ_REPORTES"`) y correr `--entidad muni --reporte --aviso`. Debe dar `status` 1, stderr con `error: no se pudo escribir el reporte: $MATRIZ_REPORTES/muni/matriz-paquetes-2026-11-28.md`, stdout con `Atrasos con aviso: 2` y `[ -s "$AVISO_LOG" ]`.

4. **`matriz-paquetes:228-229` — comentario obsoleto.**
   - Qué está mal: dice «Tarea 2: … Los pasos de --reporte y --aviso llegan en la Tarea 3», pero ya están implementados más abajo.
   - Corrección: dejarlo en «Flujo principal.» y, de paso, cambiar «prints» por «imprime» en `:83`.

## Lo que sí cumple

- **Tests del plan:** los 46 de `tests/matriz-paquetes.bats` coinciden con los del plan y prueban comportamiento real (argv de `gh`, token por entorno, formato md con `diff`).
- **Evidencia:** `verificacion.txt` trae rojo y verde de las tres tareas y la verificación final con el comando exacto del plan y `exit=0`; es coherente con el diff y los commits.
- **Seguridad:**
  - el token va solo en el entorno del hijo y el stderr de `gh` nunca se imprime;
  - el repo del paquete se deriva por convención de la entidad, no del lock;
  - las versiones del lock se filtran antes de llegar a la tabla o al aviso;
  - `MATRIZ_FECHA` está validada antes de usarse en la ruta del reporte;
  - no hay secretos en el código.
- **Desviaciones aceptadas:**
  - `TOKEN` agregado al `unset` de `:321`;
  - `# shellcheck disable=SC2016` con motivo en el ayudante, necesario para que `shellcheck -x` quede limpio;
  - `jq -Rs` en `imprimir_json`.
- **Alcance:** el diff toca solo `matriz-paquetes`, los dos archivos de tests y la evidencia del carril. `archivos.txt` lista unas 265 rutas que no corresponden a este diff (el parche y `log.txt` muestran 5 archivos); parece un problema del arnés, no del constructor.
- **Escáneres:** `universal-pattern-detector` reportó «0 archivos analizados» porque no analiza shell; no cuenta como aprobación ni como fallo.

VEREDICTO: CAMBIOS
