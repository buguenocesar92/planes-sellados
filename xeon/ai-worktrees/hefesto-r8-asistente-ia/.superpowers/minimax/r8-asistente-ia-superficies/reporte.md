# Reporte — r8-asistente-ia-superficies

Constructor (MiniMax), worktree `~/ai-worktrees/hefesto-r8-asistente-ia`, rama
`feature/r8-asistente-ia-spec`. Base del plan: `3a5951d`. Estado: plan completo, los tres commits
locales están hechos y la compuerta de entrega sale en 0.

## Qué se construyó

| Tarea | Commit | Qué quedó |
|---|---|---|
| 1 | `bad39d2` | `Actor` (tipo + id), `Ambito` con `tipoDeActor`/`claveDeActor()`, contratos tipados con `Authenticatable`, `FabricaDeAmbito` y `Asistente` que preguntan por la persona y no por el modelo de staff, tope diario por actor (`asistente:actor:{tipo}:{id}`), auditoría que nombra al actor solo si es un `Model`. |
| 2 | `9e2a39d` | `config/asistente.php` con `actores` (de fábrica, solo `App\Models\User`); el job rehidrata al actor solo si su clase está en esa lista, y si no, guarda `['error' => 'AccesoDenegado']` sin llamar al asistente ni al proveedor. |
| 3 | `7c6e670` | `EstadoDeRespuesta` (contrato con claves fijas: `estado, texto, citas, encontrado, error`), `Asistente::estadoDe()`, y el proveedor deja de importar la clase de excepción del cliente HTTP. |
| — | `c3f69ae` | Línea en `CHANGELOG.md` (sección sin publicar). |

Ningún patrón de diseño nuevo: la evaluación del arquitecto dijo que no amerita ninguno y así
quedó (un objeto de valor y ensanchar tipos, nada más).

## Desviaciones del plan, y por qué

1. **El job se cambió en la Tarea 1, no en la Tarea 2.** La Tarea 1 exige que ningún archivo de
   `app/Asistente/` siga importando `App\Models\User`, y `Asistente::encolar()` ya no puede pasar
   «un id» al job: el id de un actor puede ser `int|string` y el job lo necesita para resolver a
   la persona. Así que el constructor del job pasó a `(string $tipoDeActor, int|string $actorId,
   string $pregunta, string $clave)` en la Tarea 1, con la clave de caché por actor. La Tarea 2
   aportó lo que el plan le pedía: la lista `asistente.actores` y la negativa a rehidrar un tipo
   que no esté declarado. El estado final es el que el plan describe.
2. **`ProveedorAnthropic` cambió en la Tarea 3.** La regla de frontera del plan prohíbe
   `Illuminate\Http\` en `app/Asistente/`, y el proveedor importaba
   `Illuminate\Http\Client\ConnectionException`. Ahora captura `\Throwable` y reconoce el fallo de
   conexión por el nombre de la clase; cualquier otro fallo sube tal cual (tapar un error de
   programación con un «el proveedor no respondió» dejaría la suite mintiendo). El
   comportamiento observable es el mismo: la conexión fallida sigue siendo
   `ProveedorNoDisponible`.
3. **`config/asistente.php` usa `\App\Models\User::class` con el `use` importado** (Pint deja el
   `use` y acorta la referencia; el test de fábrica lee el archivo y compara contra `User::class`).

## Lo que hay que saber de la evidencia

- **Los «warnings» de PHPUnit son del entorno, no del código.** Este worktree no tiene `.env`, y
  el bootstrap de Dotenv avisa de que no lo encuentra en cada test. Aparece igual en tests que no
  toqué (`AmbitoTest`) y en los que no existen en el plan. Los códigos de salida que registra
  `verificacion.txt` son todos 0 (salvo los dos `exit=1` intermedios, explicados abajo). Crear el
  `.env` está bloqueado por la política de la sesión, así que no se hizo.
- **Dos verificaciones salieron en 1 y se repitieron** (la compuerta de entrega mira el último
  bloque de cada par, y quedó en verde):
  - Tarea 1: la primera corrida de la regresión murió con «Cannot redeclare
    `ResponderPregunta::claveDeRespuesta()`» — el método estático y el de instancia se llamaban
    igual. Corregido y repetida.
  - Tarea 2: la primera corrida falló porque el hook de Pint había borrado el `use` del modelo de
    staff y `User::class` resolvía a la clase global. Corregido y repetida.
- **El rojo de la Tarea 1 se registró al final del archivo, no al principio.** El rojo ya lo había
  confirmado el arquitecto (11 fallos) antes de que existiera código, y esta sesión lo volvió a
  ver al arrancar. Para dejar la marca con el protocolo de `verificar.sh` (`--rojo`), se reprodujo
  el estado previo a la implementación revirtiendo `app/` y `config/asistente.php` al commit base
  `3a5951d` (los dos archivos nuevos se movieron a un lado), se corrió el comando —que falló con
  `Tests: 11 failed`— y se restauró el código desde `HEAD`. El árbol quedó igual que estaba
  (todo commiteado) y la suite volvió a dar 98 tests en verde después de restaurar.
## Escáneres

- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO (66 archivos analizados).
- `universal-pattern-detector --with-semgrep .` → salida 0. Los hallazgos son BAJO y no se
  siguieron: `Asistente` como «clase masiva» (368 líneas) y `preguntar`/`auditar` como métodos
  extensos ya lo eran antes de este cambio, y el plan decidió explícitamente que el orquestador no
  se descompone en clases Action. El plan pone «cambiar herramientas, fuentes, prompt,
  seudonimizador o proveedor» fuera de alcance.

## Fuera de alcance, respetado

No se tocó ninguna ruta, controlador, página de Inertia, endpoint de API ni recurso Filament del
asistente; no se creó el guard de cliente ni el modelo `Customer`; no se sembraron permisos para
otro guard; no se agregó ninguna dependencia; no se hizo push, PR ni merge.
