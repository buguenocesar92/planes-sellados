## Revisión ronda 2: modulo-soporte (ola 1)

**Lo pendiente de la revisión 1 quedó resuelto:**
- `red-team-fuzzer` salió con 0, sin hallazgos ALTO ni MEDIO, sobre 45 archivos del diff contra develop.
- `universal-pattern-detector --with-semgrep` salió con 0, sin hallazgos ALTO ni MEDIO. Tiene 5 BAJO (dos `match` de enums, dos métodos largos y un constructor de 14 parámetros). El plan ya decidió que esto no amerita un patrón de diseño.

**Contra el plan:**
- **Tareas 1 a 6.** El código está todo en `presets/modulos/soporte/src` y cumple cada criterio:
  - `MinutosHabiles` trabaja con timestamps reales y arma los tramos con `CarbonImmutable::create(..., zona)`.
  - El reloj de SLA valida los tramos y conserva el incumplido.
  - La bolsa usa solo enteros, y el `max(0)` y `porOmision` están marcados PROVISIONAL en el docblock y en el README.
  - Las migraciones crean la FK compuesta `(tenant_id, calendario_id)` sin SQL crudo.
  - El lector abre un solo `fopen`, hace `fstat` sobre el descriptor, aplica el límite exacto `maxBytes+1` y sus códigos de error son cortos.
  - El validador comprueba tipo y presencia de cada campo y sanea los ids en los mensajes.
  - El mapeador no lleva `actor`, `tenant`, `history.text` ni `detail`.
- **Tests.** Son los del plan, literales. Hay un solo agregado: una llamada a `Arranque::registrarAutoload()` al inicio de cada archivo, y `Arranque` usa `dirname(__DIR__, 4)` en lugar de `base_path()`. El commit lo justifica: Pest evalúa `throws(Clase::class)` al registrar el test, y sin el autoload compararía el mensaje en vez de la clase, así que el test pasaría en falso. Con el cambio los tests prueban más, no menos.
- **Alcance.** El diff contra `origin/develop` no toca `app`, `config`, `database`, `routes`, `resources`, `composer.*`, `package.json`, `phpstan.neon` ni `phpunit.xml` (el comando salió con 0). Los cambios de Filament y gitleaks en la rama llegan por merges de develop hechos por el coordinador, no por el constructor.
- **Seguridad.** No hay entrada desde peticiones, red, SQL dinámico ni secretos. Ningún mensaje de excepción repite texto libre del respaldo, y los tests con canarios lo vigilan.
- **Cierre.** `gh pr checks 188` quedó todo en pass o skipping y se comprobó que `headRefOid` es igual al HEAD local. La CI cubre lo que no corre en el Xeon, incluido `MigracionesDelModuloTest`.

**Dos observaciones que no bloquean:**
1. **Pest muestra «warnings» en vez de «passed».** Todas las corridas verdes locales dicen `N warnings` donde el plan esperaba `N passed`. Los conteos y el exit 0 sí coinciden. El aviso es un `file_get_contents` sobre una ruta del worktree y aparece también en tests que solo tokenizan cadenas, así que viene del entorno: casi seguro el `.env` que falta en el worktree, y el constructor no puede tocar `.env*`. No es del código del módulo, y la suite completa pasó en la CI. Por eso no lo pongo como cambio.
2. **Mensaje de `Cuadratura`.** En `presets/modulos/soporte/src/Importador/Cuadratura.php:82` el período entra al mensaje sin sanear: son los primeros 7 caracteres de `date`. Con un estado ya validado eso siempre es `YYYY-MM`. Si se quiere blindar, se puede aplicar `Periodo::valido($periodo) ? $periodo : '?'`, igual que se hace con el contrato.

VEREDICTO: APROBADO
