# laravel-muni-mfa: contrato de canales y registro de canales (2026-11-16)

Rama local `feature/claude-mfa-canales-20261116` (worktree `/tmp/ai-worktrees/laravel-muni-mfa-claude-mfa-canales-20261116`),
base `5d1cd87`. Sin push, sin PR, sin despliegue.

## Qué se hizo

**Tarea 1 — el contrato de canales, el registro y los adaptadores** (commit `2ac6f0e`, plan
`.superpowers/minimax/mfa-canales-contrato/plan.md`).

El paquete tenía cuatro factores con una interfaz propia (`MetodoMfa`) y la UI los consultaba directamente. Ahora hay
un contrato único de canal (`Muni\Mfa\Contratos\MfaChannelInterface`, que extiende `MetodoMfa`) y un registro
(`Muni\Mfa\Support\MfaChannelRegistry`) que es la fuente de descubrimiento: qué canales existen, cuáles están
encendidos y en qué orden se ofrecen. Los cuatro métodos que ya existen **no se tocan**: se envuelven en adaptadores
(patrón Adaptador) para que el registro y las páginas hablen con una sola interfaz.

- `src/Canales/AdaptadorDeMetodoMfa.php`: delega `id`, `fuerza`, `etiqueta`, `registrado`, `verificar`, `registrar` y
  `quitar` en el método que envuelve; `clave()` es su `id()`, `disponiblePara()` es su `registrado()`, `iniciar()` no
  hace nada, `habilitado()` y `prioridad()` salen de la configuración.
- `src/Canales/AdaptadorDeUltimoRecurso.php` y `src/Canales/AdaptadorConDesafio.php`: el canal conserva las
  capacidades que el selector necesita (los códigos de recuperación siguen siendo de último recurso, con la fuerza
  que tiene *para esa cuenta*; la passkey sigue pudiendo descartar su desafío de un solo uso).
- `src/Canales/CanalPendiente.php`: Telegram y WhatsApp quedan registrados pero apagados: todavía no hay a quién
  mandarles el código ni contra qué comprobarlo, así que no hacen nada (`MFA_TELEGRAM_ENABLED` y
  `MFA_WHATSAPP_ENABLED` los encienden, pero no habilitan nada por sí solos).
- `src/Support/MfaChannelRegistry.php`: `habilitados()`, `disponiblesPara()` (filtra por encendido y disponible, y
  ordena por prioridad descendente, con el orden de registro en los empates) y `obtener()`. No consulta
  `metodo_minimo`: la política sigue siendo de `SelectorDeMetodos`.
- `src/Support/SelectorDeMetodos.php`: acepta `array|MfaChannelRegistry`. Con el registro usa solo los canales
  encendidos, así que la lista legacy y su política (`metodos_permitidos`, `metodo_minimo`) no cambian.
- `src/Livewire/MetodosDeVerificacion.php`: la página de métodos resuelve TOTP, passkey y recuperación desde
  `MfaChannelRegistry::obtener()` para el estado que dibuja; las operaciones (registrar, quitar, generar) siguen yendo
  a las clases de siempre.
- `config/muni-mfa.php`: sección `canales` con `enabled` y `priority` por canal. El correo nunca se apaga: lo que se
  apaga es el segundo factor entero (el interruptor maestro).

Tests nuevos: `tests/Unit/MfaChannelRegistryTest.php` (orden por prioridad, empates, `obtener()`, delegación del
adaptador, el correo que no se apaga), `tests/Feature/ProveedorTest.php` (seis canales registrados con Telegram y
WhatsApp apagados, las capacidades que el selector necesita, el selector con el mínimo de la cuenta) y
`tests/Feature/MetodosDeVerificacionDesdeElRegistroTest.php` (la página cree al registro). No se modificó ninguna
aserción existente.

## Verificación

- Suite completa: 583 pruebas en verde (Pest sobre Testbench, SQLite en memoria).
- PHPStan nivel 8 sin errores (sin baseline) y Pint en verde.
- `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`: 0 hallazgos altos y medios. Los tres BAJO que
  reportan (clase y método extensos en `MetodosDeVerificacion` y en el `register()` del proveedor) son preexistentes y
  no se tocaron: refactorizarlos está fuera del alcance de este plan.
- Revisión: Codex **APROBADO** (ronda 1, sin ítems). No quedó nada en la cola de provisionales.

## Pendiente

- Publicar la rama (push y PR) lo hace César.
- Las tareas siguientes del plan completo (Telegram, WhatsApp, dispositivos confiables, versión 1.26.0) van en planes
  propios sobre esta rama: aquí solo quedó el contrato, el registro y los adaptadores.
- El CHANGELOG y el README no se tocaron: la versión 1.26.0 y las variables nuevas se anuncian con la tarea que
  encienda Telegram y WhatsApp.
