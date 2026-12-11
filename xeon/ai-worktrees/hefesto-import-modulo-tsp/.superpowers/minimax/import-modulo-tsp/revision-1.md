**Revisión ronda 1 — `import-modulo-tsp`**

Sin ítems de cambio. Contrasté el diff completo (4 commits, 20 archivos) con el plan sellado y con las 42 marcas de `verificacion.txt`.

**Cumplimiento por tarea**
- **Tarea 1:** `Campo::$clasificacion`, `Entidad::$auditable` y `Entidad::$exposeHeadless` van al final de cada constructor y salen re-validados con `Guardia` (`Esquema.php:137-138`, `:170`). Los dos tests son los del plan.
- **Tarea 2:** `TypeSpecModuloEmitter.php` es idéntico a la implementación de referencia. El dorado tiene el sha256 del plan (`5e1b…5fd745`). Los tres archivos de test y `ApoyoTypeSpec.php` coinciden con el plan.
- **Tarea 3:** el emisor queda último en `Compilador::EMISORES` (`Compilador.php:42`) y `GENERADOR` no cambia. El `continue` de `ComandoModule.php` está donde pide el plan. En `presets/modulos/veterinaria` solo cambian `manifest.json` (una entrada) y `modulo.tsp`, que es el mismo blob que el dorado (`51523e5`). El spec cambia solo la línea indicada.
- **Tarea 4:** el paso de `ci.yml` es textual al plan y va justo antes de Pest; el test candado coincide.

**Verificaciones**
- Los cuatro rojos fallan por la causa esperada (salidas 2, 2, 2 y 1) y todos los verdes salen 0.
- Ningún test aparece como omitido: `ModuloTspCompilaTest` corrió de verdad (1–2 s por caso).
- PHPStan da `[OK] No errors`, Pint `passed`, `module verify` `"ok": true`, y la suite `Generador` sale 0.
- Los dos escáneres reportan 0 ALTO y 0 MEDIO.
- No hay marcas huérfanas ni intercaladas.

**Seguridad**
- El `.tsp` solo interpola valores que `Esquema` re-valida por regex o lista cerrada.
- El default de un enum se comprueba contra sus `values` (`Esquema.php:377`), así que no puede inyectar entre los acentos graves.
- El default de texto sale escapado por `literal()` y nunca dentro de un comentario.
- Los tests ejecutan `npx --no-install` con `Process` en arreglo, y el CI instala con `npm ci --ignore-scripts`.
- No hay secretos ni cambios fuera de alcance.

**Observaciones que no bloquean**
- Los comandos de la sección «Regeneración» y el `git status --short` de la Tarea 5.8 no quedaron registrados con `verificar.sh`. El diff prueba su resultado (mismo blob, solo dos rutas en `presets/`) y el árbol está limpio.
- `red-team-fuzzer` informa «diff contra 83a43b877b84», no `8b19ff4`. No verifiqué que ese alcance contenga los archivos del carril; el detector de patrones sí los cubrió.
- Todos los tests salen con `warnings` (`file_get_contents(/home…`, texto truncado). Es ruido del entorno del worktree sin `.env`, no del cambio.

VEREDICTO: APROBADO
