**Revisión ronda 2 — `rescate-contrato`**

El código cumple el plan en sus seis tareas, pero hay dos ítems que corregir: una verificación final que no es la del plan y un hueco de validación en las expresiones regulares.

Lo que contrasté contra el plan y coincide:
- **Spec (Tarea 1):** solo cambian §7.8, la fila 1 de §13 y la frase de §16.9.
- **Schemas (Tarea 2):** los enums y los `$defs` de comando, evento y común coinciden con las tablas. Los otros cuatro schemas no los abrí; me apoyo en los 42 tests de Node.
- **Paquete (Tareas 3 a 6):** las 113 transiciones, el algoritmo de `aplicar`, el outbox, el middleware de firma y el despachador siguen el plan.
- **Tests:** son los del plan; Pint solo movió imports.
- **Alcance:** nada fuera de la spec, `schemas/rescate`, `schemas/test/rescate.test.mjs` y `packages/hefesto-rescate`.
- **Verificaciones según `verificacion.txt`:** 13 bloques con su `fin`, rojos con salida ≠ 0 y verdes con 0. Pest 327 passed, PHPStan `[OK] No errors`, Node 136 pass (94 de base + 42 nuevos), y los dos escáneres de la ronda 1 ahora salen con 0 ALTO y exit 0.

## Cambios pedidos

1. **`.superpowers/minimax/rescate-contrato/verificacion.txt:4072` — la verificación de gitleaks no es la del plan.**
   - Se corrió `gitleaks detect --no-banner --log-opts=a8fc3f4..HEAD`: una sola línea `no leaks found`, y sin `--redact`, así que un hallazgo habría quedado en claro en el archivo.
   - El plan exige un `no leaks found` por cada uno de los siete directorios.
   - Corrección: correr en serie, tal cual:
     `bash $S/verificar.sh rescate-contrato final 'for d in src tests config routes database resources; do gitleaks dir --redact --no-banner packages/hefesto-rescate/$d || exit 1; done && gitleaks dir --redact --no-banner schemas/rescate'`
   - El bloque de `gitleaks detect` puede quedarse como extra, pero no reemplaza al del plan.

2. **Las regex ancladas con `$` aceptan un salto de línea final que el JSON Schema rechaza.**
   - En PCRE, `$` sin el modificador `D` calza antes de un `\n` final; en Ajv (JS) no. Eso rompe el criterio «los fixtures del schema y el parser PHP coinciden».
   - Escenario: `"idempotencia":"01JF5Z8Q9W3X7Y2K4M6N8P0R2T\n"` pasa `Sobre::esUlid` y llega a insertarse con 27 caracteres en una columna `ulid`. En MariaDB o Postgres, que rechazan el valor largo, eso es un 500 en vez de 422 `sobre_invalido`.
   - Lo mismo deja persistir `actor`, `sha256`, `referencia_pago` y `pagado_en` con `\n` en evidencia legal (aceptaciones, aprobación del cliente).
   - Corrección: agregar el modificador `D` (`/…$/D`, o `/…$/uD` donde ya hay `u`) en:
     - `packages/hefesto-rescate/src/Comandos/Sobre.php:70`
     - `packages/hefesto-rescate/src/Comandos/ReglasDeDatos.php:42, 63, 72, 77, 97, 98, 105, 112, 119, 140, 157, 208, 216`
     - `packages/hefesto-rescate/src/Formatos.php:15` (autorizo desviarse del literal del plan solo en ese modificador)
     - `packages/hefesto-rescate/src/Http/Controladores/EventosController.php:82`
     - `packages/hefesto-rescate/src/Http/Controladores/RescatesController.php:19`
   - Test nuevo en `tests/Feature/ComandosTest.php`, sin tocar los existentes y con el rojo registrado antes del cambio:
     - sobre con `idempotencia` terminada en `"\n"` → 422 `sobre_invalido`;
     - sobre con `rescate_id` terminado en `"\n"` → 422 `sobre_invalido`;
     - `aprobar_plan` con `actor: "usr_1\n"` → 422 `datos_invalidos` con `campos.0 = datos.actor`;
     - `pago_registrado` con `pagado_en: "2026-11-29T14:05:00Z\n"` → 422 con `campos.0 = datos.pagado_en`;
     - `Formatos::instanteValido("2026-11-29T14:05:00Z\n")` → `false`.
   - Después, repetir en serie las verificaciones `6` y `final` (pint, phpstan, pest).

## Notas para el plan B (no bloquean, no son del constructor)

- **Evento fuera de contrato.** `Despachador.php:296` aplica `publicar_parcial_gratis` sin `Detalle`, tal como dice el plan. Esa transición emite `vista_previa_gratis_lista` con `datos: {}`, y `rescate-evento-v1` exige `paginas_incluidas`, `con_marca` y `parcial`. El motor aún no conoce las páginas hechas: hay que decidir quién aporta ese dato (carril 5) antes de que el portal valide eventos.
- **Concurrencia sobre un mismo rescate.** `Despachador.php:79` lee el rescate fuera de la transacción y sin candado. Dos comandos simultáneos insertan en `rescate_comandos` (candado compartido por la FK) y luego actualizan `rescates`, lo que en InnoDB termina en deadlock y 500. No queda estado corrupto y el portal puede reintentar, pero un `lockForUpdate` al entrar a la transacción lo resuelve. De paso cierra la carrera de los manejadores que no pasan por la máquina (`aceptaciones_registradas`, `aprobacion_cliente_registrada`, `actualizar_reutilizacion`).
- **Opcionales con `null` o `""`.** Las reglas `sometimes` del plan aceptan `actor: null`, `actor: ""`, `publicar_parcial: null` y `recurso_id: ""`; el schema los rechaza. Es inofensivo hoy.

VEREDICTO: CAMBIOS
