## Crítica del plan `i141-fix-stepup-mfa-r4`

Contrasté el plan con el código. No encontré ninguna objeción que bloquee la construcción.

**Lo que comprobé y está bien**
- **Anclas en el emisor:** son correctas.
  - La plantilla `SCOPE` de `comoTenant` está en `generador/Importador/Emisor/AlcanceDeTenantEmitter.php:138-151`. Hoy solo apila el tenant y lo quita con `try/finally`: no hay ningún `set_config`.
  - El SQL del middleware está en `:215` y coincide literal con `COMO_TENANT_FIJAR`.
  - Los `use` de la plantilla (`:24-29`) aceptan `DB` después de `Auth` y `Throwable` al final sin que Pint los reordene.
- **Dorados:** solo hay dos `AlcanceDeTenant.php`, en `fixtures/emisores/…` y `fixtures/modulos/…`, y ningún `manifest.json` en `fixtures/emisores/veterinaria`. La lista de cuatro archivos de la regeneración está completa.
- **Regeneración:** `SCAFFOLD_MODULOS_DIR` existe (`generador/Importador/DirectorioDeModulos.php:19-24`). `--desde-ir` y `--reemplazar` existen (`generador/Consola/ComandoImport.php:46,48`).
- **El doble de conexión es viable:**
  - `tests/Pest.php:18-20` no aplica `RefreshDatabase` a `Generador`, así que el tearDown no llama a `rollBack` ni a `disconnect` sobre el mock.
  - `emisoresInstalar` emite el scope en vivo desde la plantilla (`ApoyoEmisores.php:115-136`), no desde el dorado. Por eso el rojo y el verde reflejan el cambio del emisor.
- **Regresión compatible:** `TenantFallaCerradoTest.php:89-117` (anidado, restauración tras fallo y la firma de `comoTenant`) sigue siendo válido con la lógica nueva en SQLite.
- **Los tests detectan una implementación mala.** Con `ordered()` y `once()`, más `disconnect` once o `shouldNotReceive` según `transactionLevel`, cada uno de estos errores hace fallar al menos un `it`:
  - leer después de fijar;
  - no restaurar;
  - tragarse el fallo de restaurar;
  - desconectar dentro de una transacción;
  - dejar `$contexto` pegado.
- **La compuerta:** `comprobar-entrega.sh` (regla 3 y regla 4, que solo mira `## Tarea <n>` numéricas) no exige un `--rojo` por tarea. Que no se repitan los rojos de la Tarea 1 no la bloquea, y el grep del rojo de la Tarea 2 se registra como verde con exit 0.
- **Ancla del CHANGELOG:** la FK compuesta está en `tests/Generador/fixtures/modulos/veterinaria/database/migrations/0002_create_vet_atenciones_table.php:46`. `## Sin publicar` y `### Corregido: la auditoría…` están en `CHANGELOG.md:6,8`.

**Observaciones menores (no cambian el veredicto)**
1. **Tarea 1:** sus «Pasos» 1-6 y su «Commit» siguen escritos como órdenes. Que no se ejecuten solo lo dice la sección «Por qué existe r4». Un constructor literal podría duplicar las filas del JSON y las constantes, y dejaría cambios sin commit que la compuerta rechaza (regla 6). Si se vuelve a sellar, conviene una línea al principio de `## Tarea 1`: «YA HECHA en `2b64e6c5`: no ejecutar Pasos 1-6 ni Commit; solo la Verificación según "Por qué existe r4"».
2. **Paso 0 de la Tarea 1:** el `uv sync --frozen` de respaldo puede necesitar red para bajar paquetes. Si falla por red, eso ya cae en el `PARA` y `bloqueo.md` que el plan prevé.
3. **Lo que queda sin probar:** el comportamiento contra PostgreSQL real y una conexión del modelo distinta de la por defecto (`DB::connection()` sin nombre, igual que el middleware). El primero ya está declarado en «Fuera de alcance»; el segundo no figura ahí.

CRITICA: SIN_OBJECIONES
