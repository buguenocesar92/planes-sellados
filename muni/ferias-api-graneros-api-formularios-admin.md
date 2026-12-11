# ferias-api-graneros — api-formularios-admin (endpoints de administración de formularios)

Rama `feature/claude-api-formularios-admin-20261107` · worktree `~/Dev/muni/.worktrees/api-formularios-admin-20261107`
· base `885b6fa` · plan `.superpowers/minimax/api-formularios-admin/plan.md` (sellado por Codex, v1).

**Revisión del arquitecto: APROBADO** (Codex, ronda 6, salida 0). La confirmación de zona sensible
queda pendiente por cuota de Copilot (ver «Pendiente»).

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | Permiso granular `gestion_ferias` leído del documento del usuario y habilidad `ferias:formularios` en el intercambio | `f040d1f` |
| 2 | Servicio `GestionFormularios` (consola y API, una sola lógica), `ResultadoGestion`, `formulariosSinFeria()` y los cinco comandos como adaptadores | `e1ee896` |
| 3 | Middleware `AutorizarFormularios`, nueve rutas y las lecturas (listar, ver, inscritos, destinos) | `bf2d86a` |
| 4 | FormRequests, escrituras (crear, configurar, abrir/cerrar) y vinculación encolada con `VincularFormulario` | `234b716` |
| 5 | Contrato de la API en `docs/FORMULARIO-SIN-FERIA.md` y su test | `28a5940` |
| correcciones | Destinos solo del tenant · reserva atómica de la vinculación · tope por funcionario probado de verdad · contrato sin errores que la API no devuelve · la API solo gestiona formularios sin feria · la documentación dice los dos caminos | `88e4ae4`, `386c77e`, `087840a`, `d291166`, `8905bc1`, `a7ee4f8`, `0f76de6`, `4867361`, `a63822a`, `457c3a6` |

## Verificación (en `verificacion.txt`)

- Suite completa aislada: **2.382 en verde**, 55 saltadas, 0 fallos.
- PHPStan nivel 8 completo: `[OK] No errors`. Pint: `PASS` (582 archivos).
- `red-team-fuzzer`: 0 ALTO / 0 MEDIO. `universal-pattern-detector --with-semgrep`: 0 ALTO / 0 MEDIO
  (36 BAJOS heurísticos, que no imponen patrón: el plan decidió no usar ninguno).
- Archivos protegidos sin diff contra la base: `config/cors.php`, `.env.example`, `phpstan.neon`,
  `tests/Feature/Ferias/ComandosFormularioTest.php`.
- `git grep` de datos de personas en trazas y registros: sin coincidencias.
- Los cinco comandos de formulario ya no hablan con `RepositorioFerias` directamente.

## Decisiones que conviene conocer

- **La habilidad no basta**: `AutorizarFormularios` relee el perfil del operador en Firestore en cada
  petición, así que quitar `gestion_ferias` corta el acceso sin esperar a que venza el token.
- **La API solo gestiona formularios sin feria** (`sinFeria === true`): el espejo de una feria normal
  responde 404 `no_existe` y se sigue configuring por `ferias:formulario-configurar`. La consola no
  cambia: el servicio distingue a sus dos clientes.
- **La vinculación se reserva con una escritura atómica** (`Cache::add`), no leyendo y después
  escribiendo: dos peticiones simultáneas no pueden responder las dos 202.
- **La API es la única que escribe** en `inscripciones_publicas/{id}`: ningún navegador escribe ahí.

## Fuera de alcance (según el plan)

- La pantalla del panel (slug `vp-panel-formularios`, repo `venta-puestos`).
- Cambios a `config/cors.php`, `.env.example` o a las reglas de Firestore.
- Que el panel deje de reescribir el espejo de las ferias normales (riesgo heredado).
- Borrado de formularios, descuento del contador y listado de inscritos (solo conteos).

## Pendiente

- **Confirmación de la revisión provisional**: el diff toca `app/Http/Middleware/` y `routes/`, que
  son zona sensible, así que la aprobación de Codex queda en cola hasta que otro arquitecto frontier la
  confirme. Se intentó cuatro veces (`claude-arquitecto.sh confirmar api-formularios-admin`): la
  primera falló porque `verificacion.txt` pasó los 2 MiB y el sanitizador no lo enviaba (ya se
  compactó, con índice, y la compuerta de entrega sigue en verde); las otras tres por falta de cuota de
  Copilot (`copilot-auto` y `copilot-gpt-6.1-sol`), con Gemini vetado para repos municipales. El
  hook `arquitecto-guard-push.sh` bloquea el push mientras tanto.
  `bash claude-arquitecto.sh confirmar api-formularios-admin` lo libera cuando haya cuota.
- **Push, merge y despliegue**: no forman parte del objetivo de este plan.
