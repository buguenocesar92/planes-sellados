**Revisión ronda 3 — `wcag-ci`: sin hallazgos bloqueantes.**

No ejecuté ningún comando. Los `cmp` de los adjuntos los contrasté leyendo adjunto y diff lado a lado, no byte a byte. De `verificacion.txt` (4678 líneas) revisé todas las marcas de inicio/fin y los resúmenes de cada bloque; el interior de las salidas largas de Pest y `node --test` se leyó por muestreo.

**Ítems de la revisión anterior**
- **Entradas «tal cual»:** corregido. `validarEntrada()` devuelve el objeto original (`e2e/wcag/informe.ts:114`, `return cruda as Excepcion`), con par rojo/verde registrado contra la implementación anterior.
- **Un commit por tarea:** corregido. Son tres commits (`a84ab4d`, `def10b6`, `aa8c57a`), en español y sin atribución a IA.

**Cumplimiento del plan**
- **Tarea 1:** `informe.ts` exporta exactamente lo pedido, no tiene imports y cumple cada regla del test. `package.json` y `tsconfig.json` quedan como pide el plan, y el lock solo cambia en la raíz.
- **Tarea 2:** `rutas.ts`, `auditar.ts`, `preparar.ts`, `consolidar.ts`, `comprobar.ts` y `wcag.config.ts` siguen la especificación. Los tres specs ya no tienen `AxeBuilder`, `NORMAS` ni el filtro propio, y el resto de cada spec está intacto (incluido `bypassCSP`). `Exclusiones.php` suma solo las dos reglas tras `storage/logs/*`.
- **Tarea 3:** el workflow, el test de `node` y los dos adjuntos menores coinciden con sus adjuntos. `CiDelNucleoTest.php` solo suma `'accesibilidad'` al inicio de la lista.
- **Fuera de alcance:** nada. `ci.yml` y los otros carriles no se tocan.

**Verificaciones según `verificacion.txt`**
- **Rojos:** tarea 1 con `ERR_MODULE_NOT_FOUND` (exit 1) y tarea 3 con 4 tests caídos (exit 2), ambos coherentes con el diff.
- **Verdes tras la última corrección:** todos los comandos del plan salen con 0.
  - `node --test`: 20 tests, `# fail 0`.
  - `tsc`: sin errores.
  - `--list`: 23 tests en `auth.setup.ts`, `accesibilidad.spec.ts` y `sitio.spec.ts`, sin los specs excluidos.
  - Pest de `tests/Generador`: exit 0 (todos los tests salen como aviso, no como ✓: son los warnings de dotenv por la falta de `.env`).
  - PHPStan `No errors`, `pint` passed, actionlint sin salida, `Política de workflows OK`.
  - `red-team-fuzzer`: 0 ALTO / 0 MEDIO.
  - `universal-pattern-detector`: 0 ALTO / 0 MEDIO, 2 BAJO (argumentos de `execFileSync` y el largo preexistente de `delArbolBase`).

**Seguridad**
- No hay shell ni secretos en el código nuevo: `git` se invoca con `execFileSync` y argumentos fijos.
- `nombreDeParte` aplana la ruta a `[a-z0-9-]`, sin posibilidad de salir del directorio de partes.
- El workflow tiene `contents: read`, actions fijadas por SHA y las PR no reciben `COMPOSER_GH_TOKEN`. Las credenciales de MariaDB son las del servicio efímero de test, igual que en `ci.yml`.

**Observaciones no bloqueantes (son del diseño del plan, no del constructor)**
1. `e2e/wcag/preparar.ts:20-23` valida antes de borrar, como dice el plan. En local, si las excepciones son inválidas, un `wcag-report.json` viejo sobrevive y `wcag:comprobar` lo leería. En CI no aplica porque el checkout es limpio. Borrar primero lo cerraría.
2. Si un test falla antes de llegar a `auditarWcag` (por ejemplo, el ingreso), esa ruta no queda en el informe y `ok` puede ser `true` con el job en rojo. Quien consuma el artefacto («graduar») debería exigir también la conclusión del job `a11y`.
3. En `pull_request`, `GITHUB_SHA` es el commit de merge, no el head de la rama. El contrato con dev-09 debe saberlo.
4. La medición real con navegador no se corrió: queda para el CI, según el plan.

VEREDICTO: APROBADO
