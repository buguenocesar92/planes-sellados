Ya terminé de revisar la ronda 2 de `seg-npm-tar`: leí el plan, el diff, el commit, `verificacion.txt`, `auditar-npm.mjs` y el test JS que valida la lista real.

**Lo que cumple el plan:**
- `tools/ci/npm-audit-excepciones.json` tiene 13 entradas, una por cada GHSA del diagnóstico, sin repetidas. Todas llevan `"paquete": "tar"` y `"vence": "2026-12-16"`, es decir, 14 días desde hoy, dentro del máximo de 45 que fija `auditar-npm.mjs:29`.
- El `motivo` usa el mismo texto en todas las entradas y cubre los cuatro puntos que pide el plan: `@capacitor/cli` es devDependency, `npm ci --omit=dev` lo deja fuera de producción, la CLI solo extrae plantillas propias y ninguna versión de Capacitor admite todavía tar 8. Como el formato no tiene campo de seguimiento, el pendiente quedó escrito dentro del motivo, como el plan admite.
- El formato es el que lee `revisarExcepcion` (`auditar-npm.mjs:119-144`): cuatro textos sin vacíos y fechas `AAAA-MM-DD` válidas.
- **Rojo y verde registrados:** con la lista vacía la auditoría real sale 1 y nombra los 13 avisos; con la lista nueva sale 0, tanto en la Tarea 1 como en la final. `red-team-fuzzer` dio 0 ALTO y 0 MEDIO.
- **Alcance:** el commit `e2b79da4` solo toca el JSON. No hay cambios en `package.json`, `package-lock.json` ni `overrides`. Lo que queda sin commitear está dentro de `.superpowers/` (la evidencia y el reporte del otro slug), y el plan lo permite.
- **Seguridad:** no hay secretos ni código ejecutable. La excepción está acotada por id y vence sola.

**Una observación que no bloquea:** `verificacion.txt` no muestra una corrida de `node --test tests/js/auditar-npm.test.js`. Ese test no cambió y sus casos usan datos propios. El único que lee el JSON real (`tests/js/auditar-npm.test.js:94-101`) llama a la misma `evaluar()` y exige cero errores, y la auditoría real con la lista nueva ya salió 0 con esa función. Con eso, el criterio «el test existente sigue en verde» queda cubierto por equivalencia. El CI lo corre igual (`.github/workflows/ci.yml:460`).

**Cuidado:** desde el 2026-12-16 ese test y la auditoría fallarán a propósito. Antes de esa fecha hay que forzar `tar >= 8.0.5` con `overrides` y probar el build del APK, o renovar la excepción con motivo.

VEREDICTO: APROBADO
