# Plan: F2 — plazos por prioridad con escalamiento

César pidió que un pendiente sin patrulla tenga un plazo según su PRIORIDAD y que, vencido, escale. Nace APAGADO: desplegarlo no manda ni un aviso nuevo ni cambia ningún plazo visible.

(Sellado sin crítica de DeepSeek: ARQ_CRITICA_PLAN=0, DeepSeek está sin saldo.)

## Diagnóstico

- `app/Console/Commands/EscalarSiNadieAtendio.php:47-51`: `HECHOS` = PANICO, DENUNCIA_NUEVA, INCIDENTE_ASIGNADO. `INCIDENTE_SIN_ATENDER` existe en `app/Avisos/PoliticaDeAvisos.php:30,51,135` y ningún camino lo emite: un incidente confirmado (`pendiente`) que nadie despacha no escala NUNCA.
- El plazo de la sala para un `pendiente` es `sla_sin_atender_min` del tipo o el global de 10 min (`app/Data/Consola/Sala/UmbralesDeSlaData.php:43`, `resources/js/consola/sala/sla.ts:45`). No mira la prioridad.
- Constancia/idempotencia: `ConstanciaDeAviso::avisarUnaVez` con clave `hecho:nivel` (tabla `avisos_emitidos`, columna `clave`). Sirve tal cual.
- `App\Notifications\Avisos\AvisoDelCad` ya acepta el hecho y `comoEscalamiento($nivel)`; no lleva PII del denunciante. `ArmadorDeMiTurno.php:303` ya lo rotula «Sin atender».
- `IncidenteDeSalaData::fromIncidente` (`:109`) manda `sla_sin_atender_min` del tipo y el muro lo copia (`IncidenteDeMuroData.php:78`). El cliente resuelve `sla_sin_atender_min ?? global`: si el SERVIDOR rellena ese campo, sala, muro y `PlazoDeLaSala::paraIncidente` (`:109`) coinciden sin tocar TypeScript.
- Interruptores Pennant: `config/features.php` + `app/Support/Interruptores/InterruptoresAdministrables.php` (sólo rol administrador, motivo obligatorio, bitácora `interruptores`). La allowlist está fijada en `tests/Feature/CambiadorDeInterruptoresTest.php:51` y `:61`.
- «Atrasados» de #321 (aún no está en develop) usa `config('despacho.atrasado_horas')`, 24 h. Acá se lee con respaldo 24: un pendiente más viejo que eso ya es «Atrasado» y NO entra al escalamiento (encender el interruptor no puede disparar un correo por cada pendiente histórico).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una regla pura y un hecho más en el comando que ya existe; hay un solo caso, no tres.

## Tarea 1 — regla pura, configuración e interruptor

Archivos: `app/Avisos/PlazoPorPrioridad.php` (nuevo), `config/avisos.php`, `.env.example`, `config/features.php`, `app/Support/Interruptores/InterruptoresAdministrables.php`, `tests/Feature/CambiadorDeInterruptoresTest.php`, `tests/Feature/Avisos/PlazoPorPrioridadTest.php` (nuevo), `tests/Unit/ConfigEnvVaciaTest.php`.

- `config/avisos.php`, clave nueva `por_prioridad` (comentario en el estilo del archivo: punto de partida, no política aprobada; sólo rigen con el interruptor encendido):
  `'alta' => ['minutos' => 5, 'margen_segundo' => 10]`, `'media' => [15, 30]`, `'baja' => [60, 120]`. Cada número `max(1, VariableDeEntorno::entero(env('AVISOS_PRIORIDAD_ALTA_MIN'), 5))`, con `AVISOS_PRIORIDAD_{ALTA,MEDIA,BAJA}_MIN` y `AVISOS_PRIORIDAD_{ALTA,MEDIA,BAJA}_SEGUNDO_MIN`. Documentarlas en `.env.example` junto a `AVISOS_ESCALAR_*`.
- Interruptor `escalar-por-prioridad` => false en `config/features.php`; entrada en `InterruptoresAdministrables` (nombre «Plazos por prioridad»; descripción de qué hace; `avisoLegal: null`; `consecuenciaAlApagar`: vuelven los plazos generales y dejan de salir esos avisos; `consecuenciaAlEncender`: los pendientes sin patrulla de las últimas 24 horas que ya pasaron su plazo avisan en los minutos siguientes a supervisión, y a jefatura en el segundo escalón, por campana y correo; confirma antes los plazos con la Dirección). Actualizar las dos listas de `CambiadorDeInterruptoresTest` y el título del test.
- `final class App\Avisos\PlazoPorPrioridad` (sin estado):
  - `public const INTERRUPTOR = 'escalar-por-prioridad';`
  - `vigente(): bool` → `Feature::active(self::INTERRUPTOR)`.
  - `sinAtenderMin(Incidente $incidente): ?int` → `$incidente->tipo?->sla_sin_atender_min` si no es null; si es null, los minutos de la prioridad cuando `vigente()`; si no, null (= el global).
  - `minutosDelEscalon(Incidente $incidente, int $nivel): int` → nivel 1: SLA propio del tipo o minutos de la prioridad; nivel 2: eso más `margen_segundo` de la prioridad. No consulta el interruptor.
- Tests (`PlazoPorPrioridadTest`, con `RefreshDatabase`), como mínimo estos casos:
  1. `it('nace apagado y no cambia ningún plazo')`: `config('features.escalar-por-prioridad')` false, `vigente()` false, `sinAtenderMin()` null para cada prioridad.
  2. Encendido con `Feature::activate(...)`: 5/15/60 por prioridad.
  3. El SLA propio del tipo manda siempre, encendido o apagado (tipo con 8 → 8).
  4. `minutosDelEscalon`: alta 5 y 15; media 15 y 45; baja 60 y 180; tipo con SLA 8 y prioridad alta: 8 y 18.
  5. En `ConfigEnvVaciaTest`: `''`, `'true'`, `'abc'` dan el valor por omisión; `'0'` y `'-3'` dan 1; `'7'` da 7.

Verificación (P = `/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5`, scripts ya listos que serializan con flock y usan la MariaDB propia del carril; corre SIEMPRE desde la raíz del worktree):

```bash
bash "$S/verificar.sh" plazos-prioridad 1 --rojo '/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5/pest.sh tests/Feature/Avisos/PlazoPorPrioridadTest.php'
bash "$S/verificar.sh" plazos-prioridad 1 '/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5/pest.sh tests/Feature/Avisos/PlazoPorPrioridadTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Unit/ConfigEnvVaciaTest.php tests/Feature/InterruptoresDeFeaturesTest.php'
```

Commit: `feat(avisos): plazos por prioridad configurables, con interruptor que nace apagado`.

## Tarea 2 — escalamiento

Archivos: `app/Console/Commands/EscalarSiNadieAtendio.php`, `tests/Feature/EscalamientoPorPrioridadTest.php` (nuevo).

- En `handle()`, después del bucle de `HECHOS` y sólo si `PlazoPorPrioridad::vigente()`, escalar el hecho `PoliticaDeAvisos::INCIDENTE_SIN_ATENDER` reutilizando `yaEscalados()`, `claveDeConstancia()` y `escalar()` (extraer lo común; NO dupliques el envío ni la constancia). Apagado: ni una consulta nueva.
- Candidatos: estado exactamente `pendiente` (el `sin_confirmar` ya lo cubre DENUNCIA_NUEVA), tipo distinto de `TipoIncidente::CODIGO_PANICO_PATRULLA` (ya lo cubre PANICO; un `tipo` nulo sí entra), `created_at` entre `now()->subHours(max(1, (int) config('despacho.atrasado_horas', 24)))` y ahora, con `tipo` precargado. El vencimiento fino se filtra en PHP con `PlazoPorPrioridad::minutosDelEscalon()`: la consulta está acotada por estado, ventana e índice `(estado, created_at)`.
- Nivel 1: vencido el nivel 1 y NO el 2, sin fila en `cola_de_turno` (en cola, la central ya decidió quién va), a `PoliticaDeAvisos::rolesDelPrimerEscalon()`. Nivel 2: vencido el nivel 2, en cola o no, a `config('avisos.escalar.roles_segundo_escalon')`. Así un mismo incidente nunca manda los dos avisos en una corrida. Si no hay roles de segundo escalón configurados, el nivel 1 cubre también a los que ya pasaron el 2, y el nivel 2 no corre.
- El comando sigue corriendo si un envío falla igual que hoy; no cambia el comportamiento de los tres hechos existentes.
- Tests, con `Notification::fake()` y `RolesSeeder` (usuarios operador, supervisor, jefatura, administrador, patrullero), como mínimo:
  1. **Apagado no manda nada**: pendientes alta/media/baja de hace 10 h → `Notification::assertNothingSent()` y `avisos_emitidos` sin filas con clave `incidente_sin_atender:%`.
  2. Encendido, por prioridad (dataset alta 5, media 15, baja 60): a `minutos - 1` no sale; a `minutos + 1` sale a supervisor y administrador, no a operador, patrullero ni jefatura; tres corridas = un solo aviso.
  3. Segundo escalón: a `minutos + margen + 1` sale UN aviso, nivel 2, a supervisor, jefatura y administrador, aunque nunca hubiera salido el nivel 1; y con el nivel 1 ya avisado, el 2 igual sale una vez.
  4. No escalan: sin_confirmar (de origen no ciudadano), asignado, aceptado, en_sitio, resuelto, cancelado, pánico pendiente (por ESTE hecho), ni un pendiente de hace 25 h; con `despacho.atrasado_horas` = 6, tampoco el de 7 h.
  5. En cola (`ColaDeTurno::factory()`): el nivel 1 no sale; el nivel 2 sí.
  6. El SLA propio del tipo manda sobre la prioridad.
  7. Apagar después de encender: deja de mandar.
  8. Sin roles de segundo escalón: un vencido de nivel 2 recibe el nivel 1 una vez.
  9. El payload (`toArray`) y el correo no contienen `reportado_por`, `reportante_rut_norm` ni `reportante_telefono` (crear el incidente con valores ficticios y comprobar que no aparecen).

```bash
bash "$S/verificar.sh" plazos-prioridad 2 --rojo '/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5/pest.sh tests/Feature/EscalamientoPorPrioridadTest.php'
bash "$S/verificar.sh" plazos-prioridad 2 '/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5/pest.sh tests/Feature/EscalamientoPorPrioridadTest.php tests/Feature/EscalamientoSinAtenderTest.php tests/Feature/CierreDelPanicoTest.php tests/Feature/ConstanciaDeAvisoTest.php tests/Unit/PoliticaDeAvisosTest.php'
```

Commit: `feat(avisos): un pendiente sin patrulla escala según su prioridad, sólo con el interruptor encendido`.

## Tarea 3 — la sala muestra el mismo plazo, y el runbook

Archivos: `app/Data/Consola/Sala/IncidenteDeSalaData.php`, `app/Support/Consola/PlazoDeLaSala.php`, `docs/DESPLIEGUE.md`, `tests/Feature/Consola/PlazoPorPrioridadEnLaSalaTest.php` (nuevo).

- `IncidenteDeSalaData::fromIncidente` y `PlazoDeLaSala::paraIncidente` usan `PlazoPorPrioridad::sinAtenderMin($incidente)` en vez de `$tipo?->sla_sin_atender_min`. Nada más: ni TypeScript ni tipos generados cambian.
- `docs/DESPLIEGUE.md`: sección corta «Encender los plazos por prioridad (`escalar-por-prioridad`)»: qué hace, valores y variables, a quién avisa, qué pasa al encender, cómo apagar, y que la Dirección confirma los plazos antes.
- Tests: apagado, el dato de la sala trae el del tipo o null (sin cambios) y `paraIncidente` usa 10; encendido trae 5/15/60 y `paraIncidente()['umbral_min']` es el mismo; el tipo con SLA propio manda; el dato del muro trae el mismo valor; armar la sala con 10 incidentes encendida no agrega consultas por incidente (comparar el número de consultas con 1 y con 10 incidentes).

```bash
bash "$S/verificar.sh" plazos-prioridad 3 --rojo '/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5/pest.sh tests/Feature/Consola/PlazoPorPrioridadEnLaSalaTest.php'
bash "$S/verificar.sh" plazos-prioridad 3 '/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5/pest.sh tests/Feature/Consola/PlazoPorPrioridadEnLaSalaTest.php tests/Feature/Consola/PlazoDeLaSalaTest.php tests/Feature/Consola/SalaDataTest.php'
```

Commit: `feat(consola): la sala y el muro muestran el plazo por prioridad cuando está encendido`.

## Tarea final

```bash
bash "$S/verificar.sh" plazos-prioridad final '/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5/pest.sh tests/Feature/Avisos tests/Feature/EscalamientoPorPrioridadTest.php tests/Feature/EscalamientoSinAtenderTest.php tests/Feature/Consola/PlazoPorPrioridadEnLaSalaTest.php tests/Feature/Consola/PlazoDeLaSalaTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/CandadosDelEcosistemaTest.php tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" plazos-prioridad final '/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5/php.sh ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" plazos-prioridad final '/tmp/claude-1000/-home-cesar-Dev/cc395604-fca2-4949-9243-15ef5e9ef9d0/scratchpad/f2f5/php.sh ./vendor/bin/pint --test $(git diff --name-only --diff-filter=AM d09f331b -- "*.php")'
bash "$S/verificar.sh" plazos-prioridad final 'red-team-fuzzer .'
bash "$S/verificar.sh" plazos-prioridad final 'universal-pattern-detector --with-semgrep .'
```

Si un test de `CandadosDelEcosistemaTest` falla también en `d09f331b` por el entorno, déjalo escrito en `reporte.md` con la prueba y no lo toques. Reglas: nunca la suite completa ni `--parallel`; nunca el push; no edites `CHANGELOG.md`; sin datos personales; commits en español con `git commit --only -- <rutas>` sin atribución a IA; no toques otros worktrees ni contenedores.

## Fuera de alcance

- Cambiar los plazos o destinatarios de pánico, denuncia y asignado.
- Cerrar o reasignar incidentes solos. Subir la prioridad sola.
- Editar los plazos desde el panel (sólo variables de entorno y SLA por tipo).
- «Atrasados» (#321), TypeScript de la sala, app de terreno.

PLAN_LISTO
