## Crítica del plan `delegado-por-designar`

Contrasté el plan con el código real. No encontré objeciones que bloqueen el plan.

**Lo que está bien:**
- **Las referencias de línea son correctas:**
  - `ExportacionDeDatos.php:84` y `ExportarRatCommand.php:62`.
  - En `ExportarRatCommand.php`: `:235` (fin del docblock), `:244` y `:248` (`blank`).
  - En `DiagnosticoCommand.php`: `:119` (filtro), `:134` (texto de solo delegado), `:141` (`arreglo`) y `:72` (`FAILURE`).
  - `config/privacidad.php:146-150` y `CHANGELOG.md:10` (`## [1.27.4] - 2026-12-05`).
  - El bloque `.env` de `docs/privacidad/modulo.md` termina en `PRIVACIDAD_RETENCION_HORA=03:30`, como dice el plan.
- **Los `use` nuevos quedan en orden alfabético:** `Contratos\…` < `DelegadoDeProteccion` < `Modelos\…`. El preset `laravel` de `pint.json` lo acepta.
- **Los conteos esperados de la Tarea 2 cuadran:** 13 casos (4+1+4+1+2+1). Sin cablear pasan 3: la copia con «por designar» literal (hoy ya sale así por `(string)`), el RAT con delegado real y el diagnóstico aprobado. El caso `'  Ana Pérez Rojas  '` falla hoy porque nada recorta los espacios. Resultado: `10 failed, 3 passed`, igual que el plan.
- **La Tarea 1 suma 10 casos (1+7+1+1).**
- **`toBe` exacto sobre `$rat['responsable']`:** el spread conserva el orden de las claves `nombre, contacto, delegado` (`config/privacidad.php:147-149`), así que la comparación estricta pasa.
- **El diagnóstico da «Falta 1 cosa»:** el test enlaza `ResuelveTitularesVencidos` y `PropagaSupresion`, y fija `disco_evidencia=local`. Así, el responsable es el único hallazgo (`DiagnosticoCommand.php:153-199`).
- **Los tests existentes no cambian:** `DiagnosticoAdopcionTest.php:97-100` y `ExportarRatTest.php:180-199` siguen viendo las subcadenas que afirman (`es una persona y no un buzón`, `delegado de protección de datos`, `contacto para ejercer derechos`).
- **Los dos `grep` de «regla única» dan salida 0 tras el cambio:** después de cablear, las líneas que quedan con `blank(` no mencionan `delegado`, y ninguna cadena nueva escribe `'por designar'` entre comillas simples.
- **Seguridad:** no hay entrada del usuario, host ni SQL nuevos, así que no hay riesgo de SSRF, IDOR ni inyección. Tampoco se leen secretos.

**Observaciones menores (no bloquean):**
1. **Indentación del docblock en la Tarea 2:** el bloque viene dentro de una lista de markdown, así que muestra 10 espacios antes del `*`. Un constructor literal podría pegar esos 10 en vez de los 5 que usa el archivo (`ExportarRatCommand.php:229-236`), y entonces `pint --test` falla en la verificación final. Corrección sugerida: decir «indentado con 5 espacios, igual que la línea `     * resuelto, no si la variable existe.`». Otra opción es permitir correr `./vendor/bin/pint` sobre los archivos tocados antes del commit.
2. **El último test de la Tarea 1 aporta poco:** el caso `PRIVACIDAD_DELEGADO=` presente y vacía termina comprobando `designado('')`, que el dataset ya cubre. No hace daño y deja escrito el contrato con `env()`, así que se puede dejar.
3. **Revisión de consumidores desactualizada:** el CHANGELOG dice que se revisaron `laravel-arcop-panel` y `laravel-muni-ui` en clones de `develop` del 2026-10-24. Conviene volver a revisarlos antes de publicar la 1.28.0. El plan ya lo deja como riesgo en «Fuera de alcance», así que no es una objeción.

**Lo que no pude comprobar:** no busqué con grep en todo `src/` y `resources/` otros lectores de `privacidad.responsable.delegado`. Mi subagente no tenía grep, y yo solo abrí `EntregaDeCopia.php` y el inicio de `Informaciones.php`; ninguno usa el delegado. La afirmación del plan de que solo hay cuatro puntos de uso queda sin confirmar. Si hubiera otro lector, la verificación «Regla única» de la Tarea 2 lo detectaría solo cuando usa `blank()` o `trim()` sobre el delegado en `src/Privacidad/Console` o en `ExportacionDeDatos.php`. Un lector en otro archivo, o uno que use otra comprobación, pasaría sin aviso.

CRITICA: SIN_OBJECIONES
