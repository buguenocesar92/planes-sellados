# Plan: calify-legal (calify-fit-api, Hefesto, zona sensible: textos legales y datos de salud)

- **Rama y base:** rama `feature/claude-calify-legal`, en el worktree `~/ai-worktrees/calify-legal`. Base `origin/develop` = `7f70a5d`. Commit de los borradores del arquitecto: `19334c1`.
- **Estado al replanificar (ronda 3, 6-dic):** las Tareas 1 a 5 están **CUMPLIDAS** y commiteadas (`a76593d`, `1e2d3ed`, `452cff3`, `8aaf3a0` y `38e069d`). La revisión de la ronda 1 confirmó que coinciden con el plan. **No se rehacen ni se tocan.** Lo único que se construye en esta ronda es la **Tarea 6**.
- **Cadena:** construye MiniMax y revisa la cadena de `revisar` (zona sensible: la aprobación de Copilot queda provisional y la confirma otra casa). Gemini queda fuera de toda cadena.
- **Objetivo:** Calify publica sus **términos de servicio** y su **política de privacidad** en `/legal/terminos` y `/legal/privacidad`, versionados e inmutables y públicos en el dominio de la API (Tarea 5). Usa el modelo de hefesto-portal (`LegalDocument`, `LegalController`, `legal:cargar-borradores`, `legal:verificar`). Un texto sin la **aprobación del responsable** nunca se publica como vigente en producción. La aprobación la marca César en el panel, como responsable: la etiqueta dice «Aprobación del responsable», nunca «abogado».
- **Los borradores los escribió el arquitecto** en `resources/legal/borradores/terminos-servicio.md` y `resources/legal/borradores/politica-privacidad.md` (commit `19334c1`). La línea 30 de `politica-privacidad.md` la reescribió el commit `452cff3`, y el arquitecto **adopta esa redacción como propia** (ver «Cambios al plan»). El constructor **no edita ni revierte** ningún borrador.

## Datos de cliente: no

## Docker permitido

Solo se permiten estos tres comandos de Docker:
- `./tools/dev/test-aislado.sh`;
- `docker run --rm … calify-fit-api-test-git:local` (PHPStan y Pint);
- de solo lectura, `docker inspect -f '{{.State.Running}}' calify-fit-api-app-mariadb`.

Los dos primeros van siempre envueltos en `~/bin/carga-segura` y se corren de a uno.

Prohibido:
- `docker compose up/down/restart`, `docker stop/rm` y tocar contenedores ajenos (en el equipo hay contenedores municipales);
- subir `CARGA_MAX_TRABAJOS` y anidar `carga-segura`.

## Cómo se registra la evidencia

Cada comando de «Rojo» y de «Verificación» se ejecuta tal cual, en serie y nunca dos a la vez, con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`:

- **Rojos:** `bash $S/verificar.sh calify-legal <N> --rojo '<comando>'`.
- **Verificaciones de cada tarea:** `bash $S/verificar.sh calify-legal <N> '<comando>'`.
- **Verificación final:** la registra el arquitecto.

Reglas para todos los comandos:
- Cada línea de un bloque es una llamada aparte con el mismo `<N>`.
- Ningún comando lleva comillas simples por dentro.
- `verificacion.txt` es de solo anexar.

Fuera de las pruebas nombradas en cada tarea, no se cambia ninguna aserción. Si otra prueba falla, el constructor se detiene y lo escribe en `bloqueo.md`.

**Formato y análisis antes de cada commit (todas las tareas):** después de la verificación de la tarea y antes del commit, registrar con `verificar.sh <N>` estos dos comandos literales. `N` se reemplaza por el número de la tarea (por ejemplo `cl-6-pint`):

```
~/bin/carga-segura cl-N-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint RUTAS
~/bin/carga-segura cl-N-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
```

Reglas de este paso:
- **Entre `cl-N-pint` y `cl-N-stan`** se repite con `verificar.sh <N>` **solo** el primer comando de «Verificación» de la tarea (el que empieza con `~/bin/carga-segura cl-N --`), con la etiqueta cambiada a `cl-N-post`.
- **`RUTAS`** se reemplaza por la lista literal «Rutas de Pint» de la tarea, separada por espacios: Pint sin rutas formatearía el repositorio entero. Pint sin `--test` formatea solo esas rutas, que entran al commit.
- **PHPStan** debe salir 0. Si señala código literal del plan, solo se permiten cambios de tipo que no alteren el comportamiento (anotación `@var`, `assert($x !== null)`, `?? $kind`), anotados en el mensaje del commit. Cualquier otro cambio va a `bloqueo.md`.

**Commit de cada tarea:** primero `git add -- <Archivos del commit de la tarea>` y después `git commit --only -- <la misma lista>`, con la lista literal de la tarea. Después, `git status --porcelain` debe quedar vacío salvo `.superpowers/`; si no, `bloqueo.md`.

Los dos motores de prueba, escritos completos en cada comando:
- **PostgreSQL** (el de producción, `docker-compose.endurecido.yml:88`): `env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_legal`
- **MariaDB** (el de desarrollo, `docker-compose.yml:40`): `env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=mariadb TEST_AISLADO_DB=calify-fit-api-app-mariadb ./tools/dev/test-aislado.sh calify_legal_mdb`

## Prohibiciones del constructor

- No editar ni revertir `resources/legal/borradores/*.md`. En particular, **la línea 30 de `politica-privacidad.md` se queda como está** (la adoptó el arquitecto, ver «Cambios al plan»).
- No editar este plan, `verificacion.txt` ni la skill.
- No escribir la palabra «abogado» en código, vistas, etiquetas ni comentarios nuevos: la aprobación es del **responsable**.
- No citar la Ley 21.719 sin la Ley 19.628 al lado, ni afirmar que ya rige (rige desde el 15-10-2027).
- No tocar el registro (`AuthController`), el consentimiento de salud (`HealthConsent`, `ConsentController`, `ConsentTextData`) ni el frontend `calify-fit`.
- No agregar dependencias de Composer ni npm.
- En `docker-compose.endurecido.yml`, `README-despliegue.md` y `FronteraDeRol.php`, solo los cambios literales de la Tarea 5 (ya hechos).
- No modificar ningún archivo de las Tareas 1 a 5, salvo `tests/Feature/Legal/TextosLegalesPanelTest.php` en la forma exacta de la Tarea 6.
- No crear `bloqueo.md` por los puntos 1 y 2 de `revision-2.md`: quedan resueltos en «Cambios al plan» y en la Tarea 6. `bloqueo.md` es solo para un fallo no previsto en este plan.

## Diagnóstico

1. calify-fit-api no tenía textos legales: `routes/sitio.php:29-33` solo servía `/`, `/robots.txt` y `/sitemap.xml`. No había tabla `legal_documents` ni rutas `/legal`. Lo resolvieron las Tareas 1 a 5.
2. El pie del sitio (`resources/views/components/sitio/pie.blade.php:25`) decía «se tratan según la Ley 21.719, solo para el trámite que los pide». Citaba la 21.719 sola, como si rigiera, con una frase del molde municipal, y no enlazaba términos ni privacidad. Lo resolvió la Tarea 2.
3. El consentimiento de datos de salud ya existe y es aparte: `app/Support/Calify/HealthConsent.php` y el texto `calify-consentimiento-salud` en `privacidad_textos` de `hefesto/laravel-shared`.
   - Ese módulo versiona textos pero **no tiene aprobación**. Por eso los textos legales usan el modelo `LegalDocument` del portal y no `privacidad_textos`.
   - Los borradores remiten al consentimiento de salud sin reemplazarlo.
4. Producción corre en PostgreSQL (`docker-compose.endurecido.yml:88`; `docker-compose.prod.yml` está marcado obsoleto) y desarrollo en MariaDB (`docker-compose.yml:40`). La inmutabilidad en la base necesita un trigger en los dos motores; el portal solo lo tenía para MySQL/MariaDB.
5. En el despliegue real (`docker-compose.endurecido.yml`) lo único público es cloudflared → gateway → contenedor `api`.
   - `FronteraDeRol.php:35` responde 404 en ese rol fuera de `/api/v1/*` y de las sondas.
   - El backoffice, que sirve `routes/sitio.php`, solo se alcanza por la VPN.
   - Sin la Tarea 5, `/legal/*` no sería público.
6. En este repo no existen `PortalAudit` ni `Alertas`. La auditoría usa `activity()` de spatie/activitylog, y el aviso de `legal:verificar` usa `Log::warning`.
7. **Punto 1 de `revision-1.md` y `revision-2.md` (`[REPETIDO]`):** `resources/legal/borradores/politica-privacidad.md:30` cambió en `452cff3`.
   - **Texto original:** «el candado NoPromesaDeConocimientoCeroTest de la API».
   - **Texto nuevo:** «el candado de la API contra promesas falsas de cifrado».
   - **Causa:** `tests/Unit/NoPromesaDeConocimientoCeroTest.php:117-119` recorre `resources/**/*.md` (`:30-32`) y solo excluye su propio archivo. El patrón `/conocimiento[\s_-]*cero/i` (`:16`) encuentra «ConocimientoCero» dentro del nombre de la prueba, así que la nota interna del borrador hacía fallar la prueba.
   - **Ya resuelto:** el constructor escribió `bloqueo.md`, y el arquitecto autorizó el cambio en `.superpowers/minimax/calify-legal/decisiones-bloqueo-t3.md`. Faltaba registrarlo **en el plan**.
   - **Por qué MiniMax no avanzó dos veces:** la revisión pedía revertir la línea, y el plan prohíbe editar los borradores. Revertir haría fallar de nuevo `NoPromesaDeConocimientoCeroTest`. Las dos instrucciones se contradicen, así que el constructor no hizo nada.
8. **Punto 2 de `revision-1.md` y `revision-2.md` (`[REPETIDO]`):** `tests/Feature/Legal/TextosLegalesPanelTest.php:147-185` partió el candado del menú en dos `it`, por decisión del arquitecto (`.superpowers/minimax/calify-legal/decisiones-bloqueo-t4.md`). La causa está verificada en el código:
   - `NavigationManager` se registra como `scoped` (`vendor/filament/filament/src/FilamentServiceProvider.php:88-90`).
   - El menú se monta una sola vez por instancia (`vendor/filament/filament/src/Navigation/NavigationManager.php:54-56` y `:187-225`).
   - Un Resource sin acceso no se registra en ese montaje (`vendor/filament/filament/src/Resources/Resource/Concerns/HasNavigation.php:36-56`).
   - En las pruebas, dos peticiones de un mismo test comparten el contenedor, así que la segunda reutiliza el menú de la primera.
   - Bajo Octane cada petición corre en un clon de la aplicación que se vacía al terminar (`vendor/laravel/octane/src/Worker.php:75` y `:108`). Además se olvidan las instancias `scoped` (`vendor/laravel/octane/src/Listeners/FlushTemporaryContainerInstances.php:18-19`, registrado en `config/octane.php:108-110`).
   - **Lo que falta:** una prueba que **demuestre** que el menú no pasa de un usuario con permiso a uno sin él cuando se vacía como lo hace Octane. Es la Tarea 6.

## Patrones de diseño (Refactoring Guru)

**No**. Se porta el modelo del portal (un modelo con guardias de eventos, un servicio de consulta y un controlador delgado), y la Tarea 6 solo agrega una prueba. Nada de esto amerita un patrón nuevo.

## Cambios al plan

1. **Tarea 3: el arquitecto adopta la línea 30 de `politica-privacidad.md`.** La redacción de `452cff3` («el candado de la API contra promesas falsas de cifrado») queda como texto del arquitecto.
   - No cambia lo que se le pregunta a César.
   - No se toca `NoPromesaDeConocimientoCeroTest` ni su lista de exclusión.
   - La ruta del borrador se suma a «Archivos del commit» de la Tarea 3, porque entró en ese commit.
   - El punto 1 de la revisión pedía revertir la línea. Revertirla es imposible sin romper `tests/Unit/NoPromesaDeConocimientoCeroTest.php:118`, que el plan exige en verde en la Tarea 3. Por eso se usa la alternativa que la propia revisión ofrece: «que la registre como suya en el plan».
   - La Tarea 6 comprueba con `git diff --exit-code 38e069d -- resources/legal/borradores` que nadie vuelve a tocar el borrador.
2. **Tarea 4: el candado del menú quedó en dos pruebas.** La prueba literal «sin permiso no se ve el recurso ni se puede aprobar, y nadie puede borrar» terminaba con una segunda petición como `responsableLegal()`. Esas cuatro líneas pasaron a la prueba nueva «con permiso, el recurso aparece en el menú del panel».
   - Es un cambio de criterio de aceptación: dentro de un mismo test, el criterio original era imposible por la causa del punto 8 del Diagnóstico.
   - No se debilitó ninguna aserción.
   - El escenario que se perdía (dos usuarios, dos peticiones, ¿se filtra el menú?) lo cubre la prueba nueva de la Tarea 6, que vacía las instancias `scoped` igual que Octane.
3. **Dónde queda la constancia.** Revision-2 pedía dejar la constancia en `bloqueo.md`. Queda en este plan (este apartado y el punto 8 del Diagnóstico) y en un comentario dentro de la prueba (Tarea 6). Un `bloqueo.md` señala que el constructor está detenido, y aquí no hay nada detenido.
4. **Tarea 6 nueva:** una prueba de no fuga del menú bajo Octane y un comentario que explica la partición del candado.

## Tarea 1: `LegalDocument` versionado e inmutable en el modelo y en la base — CUMPLIDA (`a76593d`, no se rehace)

**Precondición (antes de empezar):** `docker inspect -f '{{.State.Running}}' calify-fit-api-app-mariadb` debe imprimir `true`. El arquitecto lo comprobó al sellar.
- **Si no imprime `true`:** el constructor no levanta nada. Escribe el motivo en `bloqueo.md`, omite las líneas `-mdb` y sigue. La prueba en MariaDB la corre el arquitecto en la verificación final.
- **Privilegios:** el arquitecto comprobó al sellar que el usuario de pruebas tiene `ALL PRIVILEGES` (incluye `TRIGGER`) sobre las bases de prueba y que `log_bin` está apagado. Si aun así la migración del trigger falla en MariaDB por privilegios: `bloqueo.md`. No se quita la rama mysql/mariadb ni la aserción `toBeIn([...])`.

**Archivos nuevos:**

- `database/migrations/2026_12_04_100000_create_legal_documents_table.php`: igual que la del portal (`hefesto-portal: database/migrations/2026_10_06_100000_create_legal_documents_table.php`).
  - **Columnas exactas:** `id`, `kind` string(30), `version` string(30), `body_md` longText, `sha256` char(64), `published_at` timestamp nullable, `approved_at` timestamp nullable, `approved_note` string(500) nullable, `approved_by_user_id` unsignedBigInteger nullable, `timestamps`.
  - **Índices:** `unique(['kind','version'])` e `index(['kind','published_at'])`.
  - **Docblock:** una fila por (tipo, versión); la vigente es la publicada más reciente; `approved_at` NULL = borrador; una versión no se edita ni se borra.
- `database/migrations/2026_12_04_100001_legal_documents_inmutable_en_la_base.php`:
  - **mysql/mariadb:** literal:
    ```php
    DB::unprepared(<<<'SQL'
        CREATE TRIGGER legal_documents_sin_reescritura BEFORE UPDATE ON legal_documents FOR EACH ROW
        BEGIN
            IF NOT (NEW.body_md <=> OLD.body_md) OR NOT (NEW.sha256 <=> OLD.sha256)
                OR NOT (NEW.kind <=> OLD.kind) OR NOT (NEW.version <=> OLD.version)
                OR NOT (NEW.published_at <=> OLD.published_at)
                OR NOT (NEW.id <=> OLD.id) OR NOT (NEW.created_at <=> OLD.created_at)
                OR (OLD.approved_at IS NULL AND NEW.approved_at IS NOT NULL AND (NEW.approved_note IS NULL OR TRIM(NEW.approved_note) = ''))
                OR (OLD.approved_at IS NOT NULL AND (NOT (NEW.approved_at <=> OLD.approved_at) OR NOT (NEW.approved_note <=> OLD.approved_note) OR NOT (NEW.approved_by_user_id <=> OLD.approved_by_user_id)))
            THEN
                SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'legal_documents es inmutable';
            END IF;
        END
        SQL);
    DB::unprepared("CREATE TRIGGER legal_documents_sin_delete BEFORE DELETE ON legal_documents FOR EACH ROW SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'legal_documents es inmutable'");
    ```
  - **pgsql:** literal:
    ```php
    DB::unprepared(<<<'SQL'
        CREATE OR REPLACE FUNCTION legal_documents_inmutable() RETURNS trigger LANGUAGE plpgsql AS $$
        BEGIN
            IF TG_OP = 'DELETE' THEN
                RAISE EXCEPTION 'legal_documents es inmutable';
            END IF;
            IF NEW.body_md IS DISTINCT FROM OLD.body_md OR NEW.sha256 IS DISTINCT FROM OLD.sha256
                OR NEW.kind IS DISTINCT FROM OLD.kind OR NEW.version IS DISTINCT FROM OLD.version
                OR NEW.published_at IS DISTINCT FROM OLD.published_at
                OR NEW.id IS DISTINCT FROM OLD.id OR NEW.created_at IS DISTINCT FROM OLD.created_at
                OR (OLD.approved_at IS NULL AND NEW.approved_at IS NOT NULL AND (NEW.approved_note IS NULL OR btrim(NEW.approved_note) = ''))
                OR (OLD.approved_at IS NOT NULL AND (NEW.approved_at IS DISTINCT FROM OLD.approved_at
                    OR NEW.approved_note IS DISTINCT FROM OLD.approved_note
                    OR NEW.approved_by_user_id IS DISTINCT FROM OLD.approved_by_user_id))
            THEN
                RAISE EXCEPTION 'legal_documents es inmutable';
            END IF;
            RETURN NEW;
        END
        $$
        SQL);
    DB::unprepared('CREATE TRIGGER legal_documents_inmutable BEFORE UPDATE OR DELETE ON legal_documents FOR EACH ROW EXECUTE FUNCTION legal_documents_inmutable()');
    ```
    - Se usa `CREATE OR REPLACE` porque `migrate:fresh` borra la tabla (y su trigger) pero no la función.
    - El docblock de la migración dice su límite: el rol de la aplicación es dueño de las tablas (`2026_11_17_000001_enable_calify_row_level_security.php:9-10`). El trigger frena escrituras accidentales y las del query builder, pero no a quien pueda ejecutar `ALTER TABLE … DISABLE TRIGGER`.
  - **Estructura literal de `up()` y de `down()`** (la exige `tests/Feature/MigracionesPortablesTest.php:106-120`): `$driver = DB::getDriverName();` y después `if (in_array($driver, ['mysql', 'mariadb'], true)) { … } elseif ($driver === 'pgsql') { … }`. Con cualquier otro driver no se instala nada (el modelo sigue protegiendo).
  - **`down()`:**
    - mysql/mariadb: `DROP TRIGGER IF EXISTS` de los dos triggers;
    - pgsql: `DROP TRIGGER IF EXISTS legal_documents_inmutable ON legal_documents` y `DROP FUNCTION IF EXISTS legal_documents_inmutable()`.
- `app/Models/LegalDocument.php`, literal (adaptado de `git -C /home/cesar/Dev/personal/hefesto-portal show origin/develop:app/Models/LegalDocument.php`):
  ```php
  <?php

  declare(strict_types=1);

  namespace App\Models;

  use Illuminate\Database\Eloquent\Builder;
  use Illuminate\Database\Eloquent\Model;
  use Illuminate\Support\Carbon;
  use InvalidArgumentException;
  use LogicException;

  /**
   * Una versión de un texto legal de Calify.
   *
   * Inmutable en lo que importa: el texto, el tipo, la versión y la fecha de
   * publicación no se reescriben nunca (un cambio es una versión nueva) y la
   * aprobación del responsable se marca una sola vez con `aprobar()`, sin vuelta
   * atrás. El hash se calcula SIEMPRE del texto al crear.
   *
   * @property int $id
   * @property string $kind
   * @property string $version
   * @property string $body_md
   * @property string $sha256
   * @property Carbon|null $published_at
   * @property Carbon|null $approved_at
   * @property string|null $approved_note
   * @property int|null $approved_by_user_id
   */
  class LegalDocument extends Model
  {
      /** Textos legales públicos de Calify. */
      public const array TIPOS = [
          'tos' => 'Términos de servicio',
          'privacy' => 'Política de privacidad',
      ];

      /** Lo único que puede cambiar en una fila ya creada (y solo de NULL a un valor). */
      private const array CAMPOS_DE_APROBACION = ['approved_at', 'approved_note', 'approved_by_user_id'];

      protected $guarded = ['id'];

      /** @return array<string, string> */
      protected function casts(): array
      {
          return [
              'published_at' => 'datetime',
              'approved_at' => 'datetime',
              'approved_by_user_id' => 'integer',
          ];
      }

      protected static function booted(): void
      {
          static::creating(function (self $documento): void {
              if (! array_key_exists($documento->kind, self::TIPOS)) {
                  throw new InvalidArgumentException("Tipo de documento legal desconocido: {$documento->kind}");
              }

              if (preg_match('/^v[0-9]{1,4}$/', $documento->version) !== 1) {
                  throw new InvalidArgumentException('La versión se escribe v1, v2, …');
              }

              $documento->sha256 = hash('sha256', $documento->body_md);
              $documento->approved_at = null;
              $documento->approved_note = null;
              $documento->approved_by_user_id = null;
          });

          static::updating(function (self $documento): void {
              $cambios = array_diff(array_keys($documento->getDirty()), [...self::CAMPOS_DE_APROBACION, 'updated_at']);

              if ($cambios !== []) {
                  throw new LogicException('Una versión legal no se reescribe: publica una versión nueva.');
              }

              if ($documento->getOriginal('approved_at') !== null) {
                  throw new LogicException('Una aprobación del responsable no se deshace ni se reescribe.');
              }

              if ($documento->approved_at !== null && trim((string) $documento->approved_note) === '') {
                  throw new LogicException('Una aprobación del responsable lleva nota.');
              }
          });

          static::deleting(fn (): never => throw new LogicException('Una versión legal no se borra: es la prueba de lo que se publicó.'));
      }

      /** Marca la aprobación del responsable (una vez). La nota dice quién y cómo aprobó. */
      public function aprobar(string $nota, ?int $porUsuario): void
      {
          if (trim($nota) === '') {
              throw new InvalidArgumentException('La aprobación lleva una nota (quién aprobó y por qué medio).');
          }

          $this->update([
              'approved_at' => now(),
              'approved_note' => mb_substr(trim($nota), 0, 500),
              'approved_by_user_id' => $porUsuario,
          ]);
      }

      public function aprobado(): bool
      {
          return $this->approved_at !== null;
      }

      /**
       * @param  Builder<self>  $query
       * @return Builder<self>
       */
      public function scopePublicados(Builder $query): Builder
      {
          return $query->whereNotNull('published_at')->where('published_at', '<=', now());
      }

      /** Desde cuándo rige: la publicación o, si la aprobación llegó después, la aprobación. */
      public function vigenteDesde(): ?Carbon
      {
          if ($this->approved_at !== null && ($this->published_at === null || $this->approved_at->gt($this->published_at))) {
              return $this->approved_at;
          }

          return $this->published_at;
      }

      public function titulo(): string
      {
          return self::TIPOS[$this->kind] ?? $this->kind;
      }
  }
  ```
- `app/Support/Legal/TextosLegales.php`, literal:
  ```php
  <?php

  declare(strict_types=1);

  namespace App\Support\Legal;

  use App\Models\LegalDocument;

  /**
   * Qué versión de cada texto legal está vigente y si el responsable la aprobó.
   *
   * Vigente = la publicada más reciente (`published_at <= now`). Vigente
   * aprobada = la publicada y aprobada más reciente: es la que se muestra en
   * producción, así que publicar una versión nueva sin aprobar no retira la
   * aprobada. Falla cerrado: un tipo sin versiones cuenta como pendiente.
   *
   * Sin estado propio (Octane): cada llamada consulta la base.
   */
  final class TextosLegales
  {
      public function vigente(string $kind): ?LegalDocument
      {
          return LegalDocument::query()
              ->publicados()
              ->where('kind', $kind)
              ->orderByDesc('published_at')
              ->orderByDesc('id')
              ->first();
      }

      public function vigenteAprobada(string $kind): ?LegalDocument
      {
          return LegalDocument::query()
              ->publicados()
              ->where('kind', $kind)
              ->whereNotNull('approved_at')
              ->orderByDesc('published_at')
              ->orderByDesc('id')
              ->first();
      }

      public function version(string $kind, string $version): ?LegalDocument
      {
          return LegalDocument::query()->publicados()->where('kind', $kind)->where('version', $version)->first();
      }

      /** ¿Todas las versiones vigentes tienen la aprobación del responsable? */
      public function aprobados(): bool
      {
          return $this->pendientes() === [];
      }

      /**
       * Tipos cuya vigente falta o está sin aprobar, en el orden de TIPOS. Una
       * sola consulta; un tipo sin ninguna fila queda pendiente.
       *
       * @return list<string>
       */
      public function pendientes(): array
      {
          $tipos = array_keys(LegalDocument::TIPOS);

          $vigentes = LegalDocument::query()
              ->publicados()
              ->whereIn('kind', $tipos)
              ->orderByDesc('published_at')
              ->orderByDesc('id')
              ->get(['id', 'kind', 'published_at', 'approved_at'])
              ->unique('kind')
              ->keyBy('kind');

          return array_values(array_filter(
              $tipos,
              fn (string $kind): bool => ! ($vigentes->get($kind)?->aprobado() ?? false),
          ));
      }
  }
  ```
- `app/Support/Legal/MarkdownLegal.php`, literal (es `hefesto-portal: app/Support/Legal/MarkdownLegal.php` en `origin/develop`):
  ```php
  <?php

  declare(strict_types=1);

  namespace App\Support\Legal;

  use Illuminate\Support\Str;

  /**
   * La conversión de los textos legales de Markdown a HTML: GFM con tablas, sin
   * HTML crudo ni enlaces inseguros. Los títulos bajan un nivel: el `<h1>` de la
   * página es el título del documento.
   */
  final class MarkdownLegal
  {
      public function html(string $markdown): string
      {
          $bajado = (string) preg_replace('/^(#{1,5})(?=\s)/m', '#$1', $markdown);

          $html = Str::markdown($bajado, ['html_input' => 'escape', 'allow_unsafe_links' => false]);

          // Una tabla ancha se desplaza dentro de su bloque, no la página; el
          // bloque desplazable tiene que alcanzarse con teclado (WCAG 2.1.1).
          return str_replace(
              ['<table>', '</table>'],
              ['<div class="legal-tabla" role="region" aria-label="Tabla" tabindex="0"><table>', '</table></div>'],
              $html,
          );
      }
  }
  ```
  `LegalController` la recibe por constructor, como en el portal.

**Helper nuevo al final de `tests/Pest.php`** (con `use App\Models\LegalDocument;` arriba si falta):

```php
/*
|--------------------------------------------------------------------------
| Textos legales
|--------------------------------------------------------------------------
*/

function documentoLegal(
    string $kind,
    string $version = 'v1',
    bool $aprobado = true,
    ?string $cuerpo = null,
    ?DateTimeInterface $publicado = null,
): LegalDocument {
    $documento = LegalDocument::query()->create([
        'kind' => $kind,
        'version' => $version,
        'body_md' => $cuerpo ?? "# {$kind}\n\nTexto de prueba de {$kind} {$version}.",
        'published_at' => $publicado ?? now()->subMinute(),
    ]);

    if ($aprobado) {
        $documento->aprobar('Aprobación de prueba', null);
    }

    return $documento->refresh();
}
```

**Prueba nueva, literal:** `tests/Feature/Legal/DocumentoLegalInmutableTest.php`

```php
<?php

use App\Models\LegalDocument;
use App\Support\Legal\TextosLegales;
use Illuminate\Database\QueryException;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

/**
 * Textos legales versionados: un cambio es una versión nueva, la aprobación del
 * responsable se marca una vez y la base rechaza reescribir lo publicado.
 */
uses(RefreshDatabase::class);

// Hora fija: las fechas d-m-Y y los «vigente desde» no dependen del reloj (.ai/rules/tests.md:40-41).
beforeEach(fn () => $this->travelTo(now()->setTime(12, 0)));

it('el hash se calcula del texto al crear y la aprobación nace vacía', function () {
    $doc = LegalDocument::query()->create([
        'kind' => 'tos',
        'version' => 'v1',
        'body_md' => 'abc',
        'sha256' => str_repeat('0', 64),
        'published_at' => now(),
        'approved_at' => now(),
        'approved_note' => 'colada',
        'approved_by_user_id' => 7,
    ]);

    expect($doc->sha256)->toBe(hash('sha256', 'abc'))
        ->and($doc->approved_at)->toBeNull()
        ->and($doc->approved_note)->toBeNull()
        ->and($doc->approved_by_user_id)->toBeNull();
});

it('rechaza un tipo desconocido y una versión mal escrita', function () {
    expect(fn () => LegalDocument::query()->create(['kind' => 'logo_notice', 'version' => 'v1', 'body_md' => 'x', 'published_at' => now()]))
        ->toThrow(InvalidArgumentException::class)
        ->and(fn () => LegalDocument::query()->create(['kind' => 'tos', 'version' => '1.0', 'body_md' => 'x', 'published_at' => now()]))
        ->toThrow(InvalidArgumentException::class);
});

it('una versión publicada no se reescribe ni se borra desde el modelo', function () {
    $doc = documentoLegal('tos', aprobado: false);

    expect(fn () => $doc->update(['body_md' => 'otro texto']))->toThrow(LogicException::class)
        ->and(fn () => $doc->delete())->toThrow(LogicException::class);
});

it('una aprobación lleva nota, no se deshace, no se reescribe y no se repite', function () {
    $borrador = documentoLegal('privacy', aprobado: false);
    $aprobado = documentoLegal('tos');

    expect(fn () => $borrador->aprobar('   ', null))->toThrow(InvalidArgumentException::class)
        ->and(fn () => $aprobado->update(['approved_at' => null]))->toThrow(LogicException::class)
        ->and(fn () => $aprobado->update(['approved_note' => 'otra nota']))->toThrow(LogicException::class)
        ->and(fn () => $aprobado->aprobar('segunda', null))->toThrow(LogicException::class)
        ->and(fn () => $borrador->update(['approved_at' => now()]))->toThrow(LogicException::class);
});

it('la base rechaza reescribir lo publicado, deshacer la aprobación o borrar una versión', function () {
    // Las dos suites (PostgreSQL y MariaDB) tienen trigger: un motor sin trigger es un error, no un salto.
    expect(DB::getDriverName())->toBeIn(['pgsql', 'mysql', 'mariadb']);
    $doc = documentoLegal('tos');
    // Cada intento va en su propio savepoint: en PostgreSQL un error deja la
    // transacción abortada y los intentos siguientes fallarían por eso, no por el trigger.
    $intento = fn (array $cambios) => fn () => DB::transaction(fn () => DB::table('legal_documents')->where('id', $doc->id)->update($cambios));

    expect($intento(['body_md' => 'reescrito']))->toThrow(QueryException::class)
        ->and($intento(['sha256' => str_repeat('a', 64)]))->toThrow(QueryException::class)
        ->and($intento(['kind' => 'privacy']))->toThrow(QueryException::class)
        ->and($intento(['version' => 'v9']))->toThrow(QueryException::class)
        ->and($intento(['published_at' => now()->addDay()]))->toThrow(QueryException::class)
        ->and($intento(['approved_at' => null]))->toThrow(QueryException::class)
        ->and($intento(['approved_note' => 'otra']))->toThrow(QueryException::class)
        ->and($intento(['approved_by_user_id' => 99]))->toThrow(QueryException::class)
        ->and($intento(['id' => $doc->id + 1000]))->toThrow(QueryException::class)
        ->and($intento(['created_at' => now()->subYear()]))->toThrow(QueryException::class)
        ->and(fn () => DB::transaction(fn () => DB::table('legal_documents')->where('id', $doc->id)->delete()))->toThrow(QueryException::class)
        ->and(DB::table('legal_documents')->where('id', $doc->id)->value('body_md'))->toBe("# tos\n\nTexto de prueba de tos v1.");
});

it('la base no acepta una aprobación sin nota', function () {
    $doc = documentoLegal('privacy', aprobado: false);

    expect(fn () => DB::transaction(fn () => DB::table('legal_documents')->where('id', $doc->id)->update(['approved_at' => now()])))
        ->toThrow(QueryException::class)
        ->and(fn () => DB::transaction(fn () => DB::table('legal_documents')->where('id', $doc->id)->update(['approved_at' => now(), 'approved_note' => '   '])))
        ->toThrow(QueryException::class);
});

it('la base deja marcar una vez la aprobación de un borrador', function () {
    $doc = documentoLegal('privacy', aprobado: false);

    DB::table('legal_documents')->where('id', $doc->id)->update(['approved_at' => now(), 'approved_note' => 'por correo']);

    expect(LegalDocument::query()->findOrFail($doc->id)->aprobado())->toBeTrue();
});

it('la vigente es la publicada más reciente y una fecha futura todavía no rige', function () {
    documentoLegal('tos', version: 'v1');
    documentoLegal('tos', version: 'v2', publicado: now()->addSecond());
    $textos = app(TextosLegales::class);

    expect($textos->vigente('tos')?->version)->toBe('v1');

    $this->travel(2)->seconds();

    expect($textos->vigente('tos')?->version)->toBe('v2')
        ->and($textos->version('tos', 'v1')?->version)->toBe('v1')
        ->and($textos->version('tos', 'v9'))->toBeNull()
        ->and($textos->pendientes())->toBe(['privacy']);
});

it('rige desde la aprobación si llegó después de la publicación', function () {
    $doc = documentoLegal('tos', aprobado: false, publicado: now()->subDays(3));

    expect($doc->vigenteDesde()?->toDateString())->toBe(now()->subDays(3)->toDateString());

    $doc->aprobar('Aprobado después', null);

    expect($doc->refresh()->vigenteDesde()?->toDateString())->toBe(now()->toDateString());
});

it('la vigente aprobada ignora una versión más nueva sin aprobar', function () {
    documentoLegal('tos', version: 'v1');
    documentoLegal('tos', version: 'v2', aprobado: false, publicado: now()->subSecond());
    $textos = app(TextosLegales::class);

    expect($textos->vigente('tos')?->version)->toBe('v2')
        ->and($textos->vigenteAprobada('tos')?->version)->toBe('v1')
        ->and($textos->vigenteAprobada('privacy'))->toBeNull()
        ->and($textos->pendientes())->toBe(['tos', 'privacy']);
});
```

**Rojo:**
```
~/bin/carga-segura cl-1-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_legal tests/Feature/Legal/DocumentoLegalInmutableTest.php
```

**Verificación:**
```
~/bin/carga-segura cl-1 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_legal tests/Feature/Legal/DocumentoLegalInmutableTest.php tests/Feature/MigracionesPortablesTest.php
~/bin/carga-segura cl-1-mdb -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=mariadb TEST_AISLADO_DB=calify-fit-api-app-mariadb ./tools/dev/test-aislado.sh calify_legal_mdb tests/Feature/Legal/DocumentoLegalInmutableTest.php
```

**Archivos del commit:** `database/migrations/2026_12_04_100000_create_legal_documents_table.php database/migrations/2026_12_04_100001_legal_documents_inmutable_en_la_base.php app/Models/LegalDocument.php app/Support/Legal/TextosLegales.php app/Support/Legal/MarkdownLegal.php tests/Pest.php tests/Feature/Legal/DocumentoLegalInmutableTest.php`

**Rutas de Pint:** las mismas.

**Commit:** `feat(legal): textos legales versionados e inmutables en el modelo y en la base`

## Tarea 2: `/legal/terminos` y `/legal/privacidad`, y el pie los enlaza — CUMPLIDA (`1e2d3ed`, no se rehace)

**Rutas:**
- Primero, entre los `use` de `routes/sitio.php:5-8`, la línea literal `use App\Http\Controllers\Sitio\LegalController;`, en orden alfabético (después de `BuscadoresController`).
- Después, dentro del grupo existente de `routes/sitio.php:29-33`, a continuación de `sitio.sitemap`:

```php
Route::middleware('throttle:legal')->group(function (): void {
    Route::get('/legal/terminos', [LegalController::class, 'terminos'])->name('sitio.legal.terminos');
    Route::get('/legal/terminos/{version}', [LegalController::class, 'terminosVersion'])->where('version', 'v[0-9]{1,4}')->name('sitio.legal.terminos.version');
    Route::get('/legal/privacidad', [LegalController::class, 'privacidad'])->name('sitio.legal.privacidad');
    Route::get('/legal/privacidad/{version}', [LegalController::class, 'privacidadVersion'])->where('version', 'v[0-9]{1,4}')->name('sitio.legal.privacidad.version');
});
```

**`app/Http/Controllers/Sitio/LegalController.php`, literal:**

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Sitio;

use App\Models\LegalDocument;
use App\Support\Legal\MarkdownLegal;
use App\Support\Legal\TextosLegales;
use Illuminate\Http\Response;

/**
 * Términos y privacidad de Calify, versionados.
 *
 * `/legal/terminos` muestra la vigente; `/legal/terminos/v1` una versión
 * concreta. Un BORRADOR (sin la aprobación del responsable) nunca se presenta
 * como definitivo: en local y en pruebas se muestra con un aviso grande y
 * `noindex`, para revisarlo; EN CUALQUIER OTRO ENTORNO la página vigente es la aprobada más
 * reciente (una versión nueva sin aprobar no la retira) y un borrador no
 * publica su texto.
 */
final class LegalController
{
    public function __construct(private readonly TextosLegales $textos, private readonly MarkdownLegal $markdown) {}

    public function terminos(): Response
    {
        return $this->pagina('tos', $this->vigenteParaMostrar('tos'));
    }

    public function privacidad(): Response
    {
        return $this->pagina('privacy', $this->vigenteParaMostrar('privacy'));
    }

    public function terminosVersion(string $version): Response
    {
        return $this->pagina('tos', $this->versionPublicable('tos', $version));
    }

    public function privacidadVersion(string $version): Response
    {
        return $this->pagina('privacy', $this->versionPublicable('privacy', $version));
    }

    private function vigenteParaMostrar(string $kind): ?LegalDocument
    {
        return $this->muestraBorradores() ? $this->textos->vigente($kind) : $this->textos->vigenteAprobada($kind);
    }

    /** Una versión concreta: fuera de local y pruebas, un borrador no existe (404), ni siquiera su número. */
    private function versionPublicable(string $kind, string $version): LegalDocument
    {
        $documento = $this->textos->version($kind, $version);

        if ($documento === null || (! $documento->aprobado() && ! $this->muestraBorradores())) {
            abort(404);
        }

        return $documento;
    }

    /** Falla cerrado: los borradores solo se ven en local y en pruebas; staging, demo y producción, no. */
    private function muestraBorradores(): bool
    {
        return app()->environment(['local', 'testing']);
    }

    private function pagina(string $kind, ?LegalDocument $documento): Response
    {
        $publicable = $documento !== null && ($documento->aprobado() || $this->muestraBorradores());
        $vigente = $this->textos->vigenteAprobada($kind);

        /** @var view-string $vista */
        $vista = 'sitio.legal';

        $html = view($vista, [
            'titulo' => LegalDocument::TIPOS[$kind],
            'documento' => $documento,
            'borrador' => $documento !== null && ! $documento->aprobado(),
            // Solo una versión APROBADA que ya no es la aprobada vigente está reemplazada;
            // un borrador posterior no es «anterior».
            'reemplazada' => $documento !== null && $documento->aprobado() && $vigente !== null && $vigente->id !== $documento->id,
            'urlVigente' => route($kind === 'tos' ? 'sitio.legal.terminos' : 'sitio.legal.privacidad', [], false),
            'html' => $publicable ? $this->markdown->html($documento->body_md) : null,
        ])->render();

        // Mismo ETag que la portada (PortadaController.php:58-61): el HTML sin
        // el nonce de esta petición, para que dos visitas iguales den 304.
        $nonce = (string) app('csp-nonce');

        return response($html)->setEtag(hash('xxh128', str_replace($nonce, '', $html)));
    }
}
```

**Vista nueva `resources/views/sitio/legal.blade.php`, literal:**

```blade
{{--
    Términos y privacidad VERSIONADOS de Calify (legal_documents). Sin la
    aprobación del responsable, en producción no se muestra el texto.
--}}
<x-sitio.layout :titulo="$titulo">
    @if ($borrador || $reemplazada || $documento === null)
        <x-slot:cabeza>
            <meta name="robots" content="noindex, nofollow">
        </x-slot:cabeza>
    @endif
    <article class="mx-auto max-w-3xl px-4 py-12" aria-labelledby="legal-titulo">
        <h1 id="legal-titulo" class="text-3xl font-semibold">{{ $titulo }}</h1>

        @if ($documento !== null)
            <p class="mt-2 text-sm text-atenuado">
                Versión {{ $documento->version }}
                @if (! $borrador && ! $reemplazada && $documento->vigenteDesde())
                    · vigente desde el {{ $documento->vigenteDesde()->timezone(config('app.timezone'))->format('d-m-Y') }}
                @endif
            </p>
        @endif

        @if ($reemplazada)
            <div role="note" class="mt-6 rounded-md border border-borde bg-superficie-2 p-4">
                <p class="font-semibold">Versión anterior: ya no rige.</p>
                <p class="mt-1">La versión vigente está en <a href="{{ $urlVigente }}" class="underline underline-offset-2">{{ $urlVigente }}</a>.</p>
            </div>
        @endif

        @if ($borrador)
            <div role="note" class="mt-6 rounded-md border border-borde bg-superficie-2 p-4">
                <p class="text-lg font-semibold">BORRADOR — sin aprobación del responsable</p>
                <p class="mt-1">Este texto todavía no está aprobado y no rige.</p>
            </div>
        @endif

        @if ($html !== null)
            <div class="legal-texto mt-8 space-y-4 leading-relaxed">{!! $html !!}</div>
        @else
            <p class="mt-8 text-lg text-atenuado">
                Este documento está en revisión y se publicará aquí, con su versión y fecha, una vez aprobado.
            </p>
        @endif
    </article>
</x-sitio.layout>
```

**CSS** al final de `resources/css/sitio.css`:

```css
@layer components {
    .legal-texto h2 { font-size: 1.5rem; font-weight: 600; margin-top: 2rem; }
    .legal-texto h3 { font-size: 1.25rem; font-weight: 600; margin-top: 1.5rem; }
    .legal-texto ul { list-style: disc; padding-left: 1.5rem; }
    .legal-texto ol { list-style: decimal; padding-left: 1.5rem; }
    .legal-texto a { text-decoration: underline; text-underline-offset: 2px; }
    .legal-texto blockquote { border-left: 4px solid currentColor; padding-left: 1rem; }
    .legal-texto .legal-tabla { overflow-x: auto; }
    .legal-texto table { border-collapse: collapse; min-width: 100%; }
    .legal-texto th, .legal-texto td { border: 1px solid currentColor; padding: 0.5rem; text-align: left; vertical-align: top; }
}
```

**Límite de peticiones con nombre** en `app/Providers/AppServiceProvider.php`, en `boot()`, justo después de `LimiteDeAccesoDePacientes::registrar();` (`:139`). Se agregan los `use` que falten: `Illuminate\Cache\RateLimiting\Limit`, `Illuminate\Http\Request`, `Illuminate\Support\Facades\RateLimiter` y `App\Support\Seguridad\OrigenDeRed`. Literal:

```php
// Textos legales públicos: por origen agrupado (un /64 de IPv6 es una sola
// cubeta), como el registro y el inicio de sesión de la PWA. Va aquí y no en
// una clase de Support a propósito: es una sola línea sin lógica propia.
RateLimiter::for('legal', fn (Request $request): Limit => Limit::perMinute(60)->by('legal:'.OrigenDeRed::grupo($request->ip())));
```

**Pie** (`resources/views/components/sitio/pie.blade.php:25`): la línea pasa a, literal:

```blade
<p>Los datos personales se tratan según la Ley 19.628 y nuestra <a href="{{ route('sitio.legal.privacidad', [], false) }}" class="inline-flex min-h-11 items-center underline underline-offset-2">política de privacidad</a>. Ver también los <a href="{{ route('sitio.legal.terminos', [], false) }}" class="inline-flex min-h-11 items-center underline underline-offset-2">términos de servicio</a>.</p>
```

**Prueba nueva, literal:** `tests/Feature/Legal/PaginasLegalesTest.php`

```php
<?php

use Illuminate\Foundation\Testing\RefreshDatabase;

/**
 * /legal/terminos y /legal/privacidad: el texto aprobado se publica con su
 * versión; sin aprobación, en producción no se muestra el texto.
 */
uses(RefreshDatabase::class);

// Hora fija: las fechas d-m-Y y los «vigente desde» no dependen del reloj (.ai/rules/tests.md:40-41).
beforeEach(function () {
    // Sin estado de Livewire de otra prueba: un <script> autoinyectado se vería.
    \Livewire\Livewire::flushState();
    $this->travelTo(now()->setTime(12, 0));
});

it('el texto aprobado se publica con su versión, sin HTML crudo y sin la marca de borrador', function () {
    documentoLegal('tos', cuerpo: "# Términos\n\n<script>alert(1)</script>\n\nCláusula **uno**. [clic](javascript:alert(1))");
    documentoLegal('privacy', cuerpo: "# Política\n\nTus datos de **salud** se tratan con tu consentimiento.");

    $terminos = (string) $this->get(route('sitio.legal.terminos'))->assertOk()->getContent();
    $privacidad = (string) $this->get(route('sitio.legal.privacidad'))->assertOk()->getContent();

    expect($terminos)->toContain('<strong>uno</strong>')
        ->and($terminos)->not->toContain('<script>alert(1)</script>')
        ->and($terminos)->not->toContain('javascript:')
        ->and($terminos)->toContain('Versión v1')
        ->and($terminos)->toContain('vigente desde el '.now()->format('d-m-Y'))
        ->and($terminos)->not->toContain('BORRADOR')
        ->and($terminos)->not->toContain('noindex')
        ->and(substr_count($terminos, '<h1'))->toBe(1)
        ->and($privacidad)->toContain('<strong>salud</strong>')
        ->and(mb_strtolower($terminos.$privacidad))->not->toContain('abogado');
});

it('en producción, sin aprobación, la página dice que está en revisión y no muestra el texto', function () {
    app()->detectEnvironment(fn () => 'production');
    documentoLegal('privacy', aprobado: false, cuerpo: "# Política\n\nTexto del borrador con nota interna.");

    $html = (string) $this->get(route('sitio.legal.privacidad'))->assertOk()
        ->assertSee('en revisión')
        ->assertDontSee('nota interna')
        ->getContent();

    expect($html)->toContain('name="robots" content="noindex');
});

it('en producción, sin ninguna versión publicada, la página tampoco muestra texto', function () {
    app()->detectEnvironment(fn () => 'production');

    $this->get(route('sitio.legal.terminos'))->assertOk()
        ->assertSee('en revisión')
        ->assertDontSee('Versión v');
});

it('en staging un borrador tampoco muestra su texto', function () {
    app()->detectEnvironment(fn () => 'staging');
    documentoLegal('tos', aprobado: false, cuerpo: "# Términos\n\nTexto del borrador de staging.");

    $this->get(route('sitio.legal.terminos'))->assertOk()
        ->assertSee('en revisión')
        ->assertDontSee('Texto del borrador de staging.');
});

it('la fecha de vigencia es la del día de publicación, justo después de medianoche', function () {
    // Aprobada a las 23:58:00 y publicada a las 23:58:30 del 4; vista a las 00:00:30 del 5: la página dice el 4.
    $this->travelTo(\Illuminate\Support\Carbon::parse('2026-12-04 23:58:00', 'America/Santiago'));
    documentoLegal('tos', publicado: now()->addSeconds(30));
    $this->travelTo(\Illuminate\Support\Carbon::parse('2026-12-05 00:00:30', 'America/Santiago'));

    $this->get(route('sitio.legal.terminos'))->assertOk()->assertSee('vigente desde el 04-12-2026');
});

it('el límite es de 60 por minuto y por origen', function () {
    documentoLegal('tos');

    foreach (range(1, 60) as $i) {
        $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.5'])->get(route('sitio.legal.terminos'))->assertOk();
    }

    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.5'])->get(route('sitio.legal.terminos'))->assertStatus(429);
    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.6'])->get(route('sitio.legal.terminos'))->assertOk();
});

it('el límite agrupa un /64 de IPv6 en una sola cubeta', function () {
    documentoLegal('tos');

    foreach (range(1, 60) as $i) {
        $this->withServerVariables(['REMOTE_ADDR' => '2001:db8:0:1::'.dechex($i)])->get(route('sitio.legal.terminos'))->assertOk();
    }

    $this->withServerVariables(['REMOTE_ADDR' => '2001:db8:0:1::ffff'])->get(route('sitio.legal.terminos'))->assertStatus(429);
    $this->withServerVariables(['REMOTE_ADDR' => '2001:db8:0:2::1'])->get(route('sitio.legal.terminos'))->assertOk();
});

it('la página legal no lleva Livewire ni scripts ejecutables, no emite cookies y es cacheable', function () {
    documentoLegal('tos');

    $respuesta = $this->get(route('sitio.legal.terminos'))->assertOk();
    $html = (string) $respuesta->getContent();

    expect($html)->not->toContain('wire:')
        ->and($html)->not->toContain('livewire')
        ->and($html)->not->toContain('x-data')
        ->and($respuesta->headers->getCookies())->toBe([])
        ->and((string) $respuesta->headers->get('Cache-Control'))->toContain('public');

    preg_match_all('/<script\b([^>]*)>/i', $html, $scripts);

    foreach ($scripts[1] as $atributos) {
        expect($atributos)->toContain('application/ld+json');
    }
});

it('en pruebas un borrador se ve con la marca grande y no se indexa', function () {
    documentoLegal('tos', aprobado: false, cuerpo: "# Términos\n\nTexto del borrador.");

    $html = (string) $this->get(route('sitio.legal.terminos'))->assertOk()
        ->assertSee('BORRADOR — sin aprobación del responsable')
        ->assertSee('Texto del borrador.')
        ->getContent();

    expect($html)->toContain('name="robots" content="noindex');
});

it('en producción una versión nueva sin aprobar no retira la vigente aprobada', function () {
    app()->detectEnvironment(fn () => 'production');
    documentoLegal('tos', version: 'v1', cuerpo: "# Términos\n\nTexto aprobado de la v1.");
    documentoLegal('tos', version: 'v2', aprobado: false, cuerpo: "# Términos\n\nBorrador de la v2.", publicado: now()->subSecond());

    $this->get(route('sitio.legal.terminos'))->assertOk()
        ->assertSee('Texto aprobado de la v1.')
        ->assertSee('Versión v1')
        ->assertDontSee('Borrador de la v2.');
});

it('en producción una versión concreta sin aprobar no existe', function () {
    app()->detectEnvironment(fn () => 'production');
    documentoLegal('tos', version: 'v1');
    documentoLegal('tos', version: 'v2', aprobado: false, cuerpo: "# T\n\nBorrador secreto de la v2.");

    $this->get(route('sitio.legal.terminos.version', 'v2'))->assertNotFound();
    $this->get(route('sitio.legal.terminos.version', 'v1'))->assertOk();
});

it('una versión anterior sigue accesible y una inexistente da 404', function () {
    documentoLegal('tos', version: 'v1', cuerpo: "# Términos\n\nTexto de la primera versión.");
    documentoLegal('tos', version: 'v2', cuerpo: "# Términos\n\nTexto de la segunda versión.", publicado: now()->addSecond());
    $this->travel(2)->seconds();

    $this->get(route('sitio.legal.terminos'))->assertOk()->assertSee('segunda versión')->assertDontSee('primera versión');
    $v1 = (string) $this->get(route('sitio.legal.terminos.version', 'v1'))->assertOk()->assertSee('primera versión')->assertSee('Versión anterior')->getContent();
    expect($v1)->toContain('name="robots" content="noindex')->and($v1)->not->toContain('vigente desde');
    $this->get(route('sitio.legal.privacidad.version', 'v9'))->assertNotFound();
    $this->get(route('sitio.legal.terminos.version', 'v9'))->assertNotFound();
    $this->get('/legal/terminos/uno')->assertNotFound();
});

it('una segunda visita igual recibe 304 con el ETag', function () {
    documentoLegal('tos');

    $etag = $this->get(route('sitio.legal.terminos'))->assertOk()->headers->get('ETag');

    expect($etag)->not->toBeNull();

    $this->get(route('sitio.legal.terminos'), ['If-None-Match' => $etag])->assertStatus(304);
});

it('el pie enlaza términos y privacidad y no cita la Ley 21.719 sola', function () {
    $html = (string) $this->get(route('sitio.portada'))->assertOk()->getContent();

    expect($html)->toContain('href="/legal/privacidad"')
        ->and($html)->toContain('href="/legal/terminos"')
        ->and($html)->toContain('Ley 19.628')
        ->and($html)->not->toContain('Ley 21.719');
});
```

**Rojo:**
```
~/bin/carga-segura cl-2-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_legal tests/Feature/Legal/PaginasLegalesTest.php
```

**Verificación:**
```
~/bin/carga-segura cl-2 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_legal tests/Feature/Legal tests/Feature/Sitio tests/Feature/CabecerasDeEndurecimientoTest.php tests/Feature/SinCabecerasArtesanalesTest.php tests/Feature/Calify/RlsDeLasRutasTest.php
```

**Cambio autorizado en una prueba existente:** `tests/Feature/Sitio/PortadaTest.php:189` pasa de `->and($html)->toContain('Ley 21.719')` a `->and($html)->toContain('Ley 19.628')`.

**Archivos del commit:** `app/Providers/AppServiceProvider.php app/Http/Controllers/Sitio/LegalController.php routes/sitio.php resources/views/sitio/legal.blade.php resources/css/sitio.css resources/views/components/sitio/pie.blade.php tests/Feature/Legal/PaginasLegalesTest.php tests/Feature/Sitio/PortadaTest.php`

**Rutas de Pint:** `app/Providers/AppServiceProvider.php app/Http/Controllers/Sitio/LegalController.php routes/sitio.php tests/Feature/Legal/PaginasLegalesTest.php tests/Feature/Sitio/PortadaTest.php`

**Commit:** `feat(legal): términos y privacidad públicos en /legal, y el pie los enlaza`

## Tarea 3: `legal:cargar-borradores` y `legal:verificar` — CUMPLIDA (`452cff3`, no se rehace)

**Archivos nuevos:**
- `config/legal.php`:
  ```php
  <?php

  /*
  | Textos legales de Calify. Viven en `legal_documents`, versionados. Sin la
  | aprobación del responsable (`approved_at`), en producción /legal/* no
  | muestra el texto. `borradores`: de dónde carga `legal:cargar-borradores` la
  | versión v1 de cada tipo cuando ese tipo no tiene ninguna; se cargan SIN aprobar.
  */

  return [
      'borradores' => [
          'tos' => 'resources/legal/borradores/terminos-servicio.md',
          'privacy' => 'resources/legal/borradores/politica-privacidad.md',
      ],
  ];
  ```
- `app/Console/Commands/CargarBorradoresLegales.php`, literal:
  ```php
  <?php

  declare(strict_types=1);

  namespace App\Console\Commands;

  use App\Models\LegalDocument;
  use Illuminate\Console\Command;
  use RuntimeException;

  /**
   * Carga la versión v1 de cada texto legal desde los BORRADORES del repo
   * (`config('legal.borradores')`) cuando ese tipo todavía no tiene ninguna
   * versión. Siempre SIN aprobación. Solo en local y en pruebas: una versión no
   * se reescribe, así que en producción la v1 la publica el responsable en el
   * panel, ya corregida, y no un borrador con preguntas abiertas.
   */
  final class CargarBorradoresLegales extends Command
  {
      protected $signature = 'legal:cargar-borradores';

      protected $description = 'Carga los borradores de términos y privacidad (sin aprobar) si ese tipo no tiene versiones; no corre en producción';

      public function handle(): int
      {
          if (! app()->environment(['local', 'testing'])) {
              $this->error('Fuera de local y pruebas no se cargan borradores: la v1 la publica el responsable en el panel, ya corregida.');

              return self::FAILURE;
          }

          /** @var array<string, string> $borradores */
          $borradores = (array) config('legal.borradores');

          foreach ($borradores as $kind => $ruta) {
              if (LegalDocument::query()->where('kind', $kind)->exists()) {
                  $this->line("{$kind}: ya tiene versiones, no se toca.");

                  continue;
              }

              $texto = @file_get_contents(base_path($ruta));

              if ($texto === false || ! str_contains($texto, 'Borrador')) {
                  throw new RuntimeException("El borrador de {$kind} ({$ruta}) no existe o no está marcado como «Borrador».");
              }

              LegalDocument::query()->create([
                  'kind' => $kind,
                  'version' => 'v1',
                  'body_md' => $texto,
                  'published_at' => now(),
              ]);

              $this->info("{$kind}: v1 cargada como BORRADOR (sin aprobación del responsable).");
          }

          return self::SUCCESS;
      }
  }
  ```
- `app/Console/Commands/VerificarTextosLegales.php`, literal:
  ```php
  <?php

  declare(strict_types=1);

  namespace App\Console\Commands;

  use App\Support\Legal\TextosLegales;
  use Illuminate\Console\Command;
  use Illuminate\Support\Facades\Log;

  /**
   * Chequeo diario: en producción, si alguna versión vigente no tiene la
   * aprobación del responsable, lo deja en el log como advertencia.
   */
  final class VerificarTextosLegales extends Command
  {
      protected $signature = 'legal:verificar';

      protected $description = 'Comprueba que los textos legales vigentes tengan la aprobación del responsable';

      public function handle(TextosLegales $textos): int
      {
          $pendientes = $textos->pendientes();

          if ($pendientes === []) {
              $this->info('Textos legales vigentes: todos aprobados.');

              return self::SUCCESS;
          }

          $lista = implode(', ', $pendientes);
          $this->warn("Sin aprobación del responsable: {$lista}.");

          if (app()->isProduction()) {
              Log::warning('Textos legales sin aprobación del responsable.', ['tipos' => $pendientes]);
          }

          return self::SUCCESS;
      }
  }
  ```
- `routes/console.php`: `Schedule::command('legal:verificar')->dailyAt('08:45')->withoutOverlapping();` junto a las demás programaciones de nivel superior (`:69-82`).
- **Cambio del arquitecto en el borrador (adoptado; ver «Cambios al plan», punto 1):** `resources/legal/borradores/politica-privacidad.md:30` queda, literal:
  `` `[REVISAR CÉSAR: confirmar qué cuentas quedan en cada caso; la aplicación (privacyCopy.ts, LIVE_NOTICE) describe solo el primero, y el candado de la API contra promesas falsas de cifrado describe el segundo.]` ``

**Prueba nueva, literal:** `tests/Feature/Legal/ComandosLegalesTest.php`

```php
<?php

use App\Models\LegalDocument;
use App\Support\Legal\TextosLegales;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Log;

uses(RefreshDatabase::class);

// Hora fija: las fechas d-m-Y y los «vigente desde» no dependen del reloj (.ai/rules/tests.md:40-41).
beforeEach(fn () => $this->travelTo(now()->setTime(12, 0)));

it('legal:cargar-borradores carga los dos textos del repo como borrador y es idempotente', function () {
    Artisan::call('legal:cargar-borradores');
    Artisan::call('legal:cargar-borradores');

    $filas = LegalDocument::query()->orderBy('kind')->get();

    expect($filas->pluck('kind')->all())->toBe(['privacy', 'tos'])
        ->and($filas->pluck('version')->unique()->all())->toBe(['v1'])
        ->and($filas->every(fn (LegalDocument $d): bool => $d->approved_at === null))->toBeTrue()
        ->and($filas->every(fn (LegalDocument $d): bool => str_contains($d->body_md, 'Borrador')))->toBeTrue()
        ->and(app(TextosLegales::class)->pendientes())->toBe(['tos', 'privacy']);
});

it('legal:cargar-borradores se niega a correr en producción', function () {
    app()->detectEnvironment(fn () => 'production');

    expect(Artisan::call('legal:cargar-borradores'))->toBe(1)
        ->and(LegalDocument::query()->count())->toBe(0);
});

it('legal:cargar-borradores no toca un tipo que ya tiene versiones', function () {
    documentoLegal('tos', cuerpo: 'Texto aprobado antes.');

    Artisan::call('legal:cargar-borradores');

    expect(LegalDocument::query()->where('kind', 'tos')->sole()->body_md)->toBe('Texto aprobado antes.')
        ->and(LegalDocument::query()->where('kind', 'privacy')->count())->toBe(1);
});

it('los borradores del repo tratan la salud como dato sensible con consentimiento y dan un canal ARCOP', function () {
    $privacidad = (string) file_get_contents(base_path('resources/legal/borradores/politica-privacidad.md'));
    $terminos = (string) file_get_contents(base_path('resources/legal/borradores/terminos-servicio.md'));

    expect($privacidad)->toContain('dato sensible')
        ->and($privacidad)->toContain('Consentimiento expreso')
        ->and($privacidad)->toContain('Retirar mi consentimiento')
        ->and($privacidad)->toContain('[CORREO DE PRIVACIDAD]')
        ->and($privacidad)->toContain('Ley 19.628')
        ->and(mb_strtolower($privacidad.$terminos))->not->toContain('abogado');
});

it('legal:verificar avisa en producción si falta una aprobación', function () {
    Log::spy();
    app()->detectEnvironment(fn () => 'production');
    documentoLegal('tos', aprobado: false);

    Artisan::call('legal:verificar');

    Log::shouldHaveReceived('warning')->once()->withArgs(
        fn (mixed $mensaje, mixed $contexto = null): bool => $mensaje === 'Textos legales sin aprobación del responsable.'
            && $contexto === ['tipos' => ['tos', 'privacy']]
    );
});

it('legal:verificar no avisa con todo aprobado ni fuera de producción', function () {
    Log::spy();

    Artisan::call('legal:verificar');
    app()->detectEnvironment(fn () => 'production');
    documentoLegal('tos');
    documentoLegal('privacy');
    Artisan::call('legal:verificar');

    Log::shouldNotHaveReceived('warning');
});

it('legal:verificar está programado cada día', function () {
    $eventos = collect(app(Schedule::class)->events())->filter(fn ($e): bool => str_contains((string) $e->command, 'legal:verificar'));

    expect($eventos)->toHaveCount(1)
        ->and($eventos->first()->expression)->toBe('45 8 * * *');
});
```

**Rojo:**
```
~/bin/carga-segura cl-3-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_legal tests/Feature/Legal/ComandosLegalesTest.php
```

**Verificación:**
```
~/bin/carga-segura cl-3 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_legal tests/Feature/Legal tests/Unit/NoPromesaDeConocimientoCeroTest.php
```

**Archivos del commit:** `config/legal.php app/Console/Commands/CargarBorradoresLegales.php app/Console/Commands/VerificarTextosLegales.php routes/console.php tests/Feature/Legal/ComandosLegalesTest.php resources/legal/borradores/politica-privacidad.md`

**Rutas de Pint:** `config/legal.php app/Console/Commands/CargarBorradoresLegales.php app/Console/Commands/VerificarTextosLegales.php routes/console.php tests/Feature/Legal/ComandosLegalesTest.php`

**Commit:** `feat(legal): carga de borradores sin aprobar y aviso diario de textos pendientes`

## Tarea 4: el panel publica versiones y marca la «Aprobación del responsable» — CUMPLIDA (`8aaf3a0`, no se rehace)

**Archivos nuevos:**
- `app/Filament/Resources/LegalDocumentResource.php`, literal:
  ```php
  <?php

  declare(strict_types=1);

  namespace App\Filament\Resources;

  use App\Filament\Resources\LegalDocumentResource\Pages\CreateLegalDocument;
  use App\Filament\Resources\LegalDocumentResource\Pages\ListLegalDocuments;
  use App\Filament\Resources\LegalDocumentResource\Pages\ViewLegalDocument;
  use App\Models\LegalDocument;
  use Filament\Actions\Action;
  use Illuminate\Auth\Access\Response;
  use Filament\Actions\ViewAction;
  use Filament\Forms\Components\DateTimePicker;
  use Filament\Forms\Components\Select;
  use Filament\Forms\Components\Textarea;
  use Filament\Forms\Components\TextInput;
  use Filament\Infolists\Components\TextEntry;
  use Filament\Notifications\Notification;
  use Filament\Resources\Resource;
  use Filament\Schemas\Components\Utilities\Get;
  use Filament\Schemas\Schema;
  use Filament\Tables\Columns\IconColumn;
  use Filament\Tables\Columns\TextColumn;
  use Filament\Tables\Table;
  use Illuminate\Database\Eloquent\Model;
  use Illuminate\Validation\Rules\Unique;

  /**
   * Textos legales versionados de Calify. Publicar = crear una versión nueva
   * (las anteriores quedan consultables); aprobar = marcar, una sola vez y con
   * nota, que el responsable aprobó ESE texto. Publicar y aprobar dejan traza en
   * `activity_log` (log `legal`); esa traza la poda `activitylog:clean` a los
   * 365 días, pero la fila conserva para siempre la fecha, la nota y quién
   * aprobó.
   */
  class LegalDocumentResource extends Resource
  {
      private const string NO_SE_BORRA = 'Una versión legal no se borra ni se reescribe: publica una versión nueva.';

      protected static ?string $model = LegalDocument::class;

      protected static string|\BackedEnum|null $navigationIcon = 'heroicon-o-scale';

      protected static string|\UnitEnum|null $navigationGroup = 'Legal';

      protected static ?string $navigationLabel = 'Textos legales';

      protected static ?string $modelLabel = 'texto legal';

      protected static ?string $pluralModelLabel = 'Textos legales';

      public static function form(Schema $schema): Schema
      {
          return $schema->components([
              Select::make('kind')->label('Documento')->options(LegalDocument::TIPOS)->required(),
              TextInput::make('version')->label('Versión')->placeholder('v2')->required()
                  ->regex('/^v[0-9]{1,4}$/')
                  ->unique(table: 'legal_documents', column: 'version', modifyRuleUsing: fn (Unique $rule, Get $get): Unique => $rule->where('kind', $get('kind'))),
              DateTimePicker::make('published_at')->label('Vigente desde')->default(now())->required()
                  // No se antedata: la fecha publicada es parte de la traza.
                  ->minDate(fn () => now()->subMinutes(5))
                  ->rule(fn () => 'after_or_equal:'.now()->subMinutes(5)->toDateTimeString()),
              Textarea::make('body_md')->label('Texto (Markdown)')->rows(24)->required()->columnSpanFull(),
          ]);
      }

      public static function table(Table $table): Table
      {
          return $table
              ->defaultSort('id', 'desc')
              ->columns([
                  TextColumn::make('kind')->label('Documento')->formatStateUsing(fn (string $state): string => LegalDocument::TIPOS[$state] ?? $state),
                  TextColumn::make('version')->label('Versión'),
                  TextColumn::make('published_at')->label('Vigente desde')->dateTime('d-m-Y H:i')->sortable(),
                  IconColumn::make('approved_at')->label('Aprobación del responsable')->boolean()
                      ->getStateUsing(fn (LegalDocument $r): bool => $r->aprobado()),
              ])
              ->recordActions([ViewAction::make()])
              ->toolbarActions([]);
      }

      public static function infolist(Schema $schema): Schema
      {
          return $schema->components([
              TextEntry::make('kind')->label('Documento')->formatStateUsing(fn (string $state): string => LegalDocument::TIPOS[$state] ?? $state),
              TextEntry::make('version')->label('Versión'),
              TextEntry::make('published_at')->label('Vigente desde')->dateTime('d-m-Y H:i'),
              TextEntry::make('approved_at')->label('Aprobación del responsable')->dateTime('d-m-Y H:i')->placeholder('BORRADOR — sin aprobar'),
              TextEntry::make('approved_note')->label('Nota de aprobación')->placeholder('—'),
              TextEntry::make('sha256')->label('Huella (sha256)'),
              TextEntry::make('body_md')->label('Texto')->columnSpanFull()->extraAttributes(['class' => 'whitespace-pre-wrap']),
          ]);
      }

      /** Marcar la aprobación del responsable: una vez, con nota y con traza. */
      public static function accionAprobar(): Action
      {
          return Action::make('aprobar')
              ->label('Marcar aprobación del responsable')
              ->icon('heroicon-o-check-badge')
              ->color('warning')
              ->requiresConfirmation()
              ->modalDescription('Confirma que apruebas como responsable EXACTAMENTE este texto (esta versión y esta huella). No se puede deshacer: un cambio posterior es una versión nueva.')
              ->schema([
                  Textarea::make('nota')->label('Quién aprobó y por qué medio')->required()->maxLength(500),
              ])
              ->visible(fn (LegalDocument $record): bool => ! $record->aprobado() && (auth()->user()?->can('update', $record) ?? false))
              ->authorize(fn (LegalDocument $record): bool => auth()->user()?->can('update', $record) ?? false)
              ->action(
                  /** @param array{nota: string} $data */
                  function (LegalDocument $record, array $data): void {
                  $record->aprobar((string) $data['nota'], auth()->id() === null ? null : (int) auth()->id());
                  activity('legal')
                      ->causedBy(auth()->user())
                      ->performedOn($record)
                      ->withProperties(['tipo' => $record->kind, 'version' => $record->version, 'sha256' => $record->sha256])
                      ->log('legal_document.approve');
                  Notification::make()->success()->title('Aprobación registrada')->send();
              });
      }

      /**
       * Filament permite lo que la policy no declara (helpers.php: sin método,
       * Response::allow()), y getDelete*AuthorizationResponse no consulta
       * canDelete (HasAuthorization.php:142-150). Por eso borrar, restaurar y
       * replicar se niegan aquí; editar se niega con canEdit, que sí se respeta.
       * El modelo y el trigger también lo impiden.
       */
      public static function canEdit(Model $record): bool
      {
          return false;
      }

      public static function getDeleteAuthorizationResponse(Model $record): Response
      {
          return Response::deny(self::NO_SE_BORRA);
      }

      public static function getDeleteAnyAuthorizationResponse(): Response
      {
          return Response::deny(self::NO_SE_BORRA);
      }

      public static function getForceDeleteAuthorizationResponse(Model $record): Response
      {
          return Response::deny(self::NO_SE_BORRA);
      }

      public static function getRestoreAuthorizationResponse(Model $record): Response
      {
          return Response::deny(self::NO_SE_BORRA);
      }

      public static function getReplicateAuthorizationResponse(Model $record): Response
      {
          return Response::deny(self::NO_SE_BORRA);
      }

      public static function getPages(): array
      {
          return [
              'index' => ListLegalDocuments::route('/'),
              'create' => CreateLegalDocument::route('/publicar'),
              'view' => ViewLegalDocument::route('/{record}'),
          ];
      }
  }
  ```
- `app/Filament/Resources/LegalDocumentResource/Pages/ListLegalDocuments.php`: `ListRecords` con `protected static string $resource = LegalDocumentResource::class;` y un `getHeaderActions()` que devuelve `[CreateAction::make()->label('Publicar versión')]` (`Filament\Actions\CreateAction`).
- `app/Filament/Resources/LegalDocumentResource/Pages/CreateLegalDocument.php`: `CreateRecord` con el mismo `$resource`, `protected static ?string $title = 'Publicar versión';` y este `afterCreate()`:
  ```php
  protected function afterCreate(): void
  {
      /** @var LegalDocument $documento */
      $documento = $this->record;

      activity('legal')
          ->causedBy(auth()->user())
          ->performedOn($documento)
          ->withProperties(['tipo' => $documento->kind, 'version' => $documento->version, 'sha256' => $documento->sha256])
          ->log('legal_document.publish');
  }
  ```
- `app/Filament/Resources/LegalDocumentResource/Pages/ViewLegalDocument.php`: `ViewRecord` con el mismo `$resource` y un `getHeaderActions()` que devuelve `[LegalDocumentResource::accionAprobar()]`, con el `@return array<Action|ActionGroup>` de `ViewBillingOrder.php`.
- `app/Policies/LegalDocumentPolicy.php`: con la forma de `BillingOrderPolicy` (`app/Policies/BillingOrderPolicy.php:19-41`).
  - **Métodos:** exactamente cuatro públicos: `viewAny` → `view_any_legal_document`, `view` → `view_legal_document`, `create` → `create_legal_document` y `update` → `update_legal_document` (aprobar).
  - **Sin** `delete` ni `deleteAny`.
  - **Docblock:** «update significa solo marcar la aprobación del responsable; borrar lo niegan el Resource (`getDelete*AuthorizationResponse`), el modelo y el trigger: una versión no se borra».
- El panel no ofrece editar ni borrar: no hay `EditAction`, `DeleteAction` ni `BulkAction`.
- `config/filament-shield.php`, en `resources.manage` (`:88-96`), junto a `RoleResource`: `LegalDocumentResource::class => ['viewAny', 'view', 'create', 'update'],` (con su `use`).

**Prueba nueva:** `tests/Feature/Legal/TextosLegalesPanelTest.php`, en el estado del commit `8aaf3a0`. Pint cambió los nombres completamente calificados (`\Filament\Facades\Filament`, `\App\Policies\LegalDocumentPolicy`) por `use` al inicio del archivo; eso está aceptado. El candado del menú quedó partido en dos pruebas («Cambios al plan», punto 2).

```php
<?php

use App\Filament\Resources\LegalDocumentResource;
use App\Filament\Resources\LegalDocumentResource\Pages\CreateLegalDocument;
use App\Filament\Resources\LegalDocumentResource\Pages\ViewLegalDocument;
use App\Models\LegalDocument;
use App\Models\User;
use App\Support\Legal\TextosLegales;
use Filament\Actions\Action;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

use function Pest\Livewire\livewire;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    config()->set('mfa.enabled', false);
    // Hora fija: las fechas d-m-Y y los «vigente desde» no dependen del reloj (.ai/rules/tests.md:40-41).
    $this->travelTo(now()->setTime(12, 0));
});

function responsableLegal(): User
{
    $user = User::factory()->create();
    $permisos = ['access_panel_admin', 'view_any_legal_document', 'view_legal_document', 'create_legal_document', 'update_legal_document'];

    foreach ($permisos as $permiso) {
        Permission::findOrCreate($permiso, 'web');
    }

    $user->givePermissionTo($permisos);

    return $user;
}

it('publicar una versión nueva la deja sin aprobar y con traza', function (): void {
    $this->actingAs(responsableLegal());

    livewire(CreateLegalDocument::class)
        ->fillForm(['kind' => 'tos', 'version' => 'v1', 'published_at' => now()->subMinute(), 'body_md' => "# T\n\nTexto"])
        ->call('create')
        ->assertHasNoFormErrors();

    $doc = LegalDocument::query()->sole();

    expect($doc->aprobado())->toBeFalse()
        ->and($doc->sha256)->toBe(hash('sha256', "# T\n\nTexto"))
        ->and(DB::table('activity_log')->where('description', 'legal_document.publish')->count())->toBe(1);
});

it('no se puede publicar una versión con fecha pasada', function (): void {
    $this->actingAs(responsableLegal());

    livewire(CreateLegalDocument::class)
        ->fillForm(['kind' => 'tos', 'version' => 'v1', 'published_at' => now()->subDay(), 'body_md' => 'x'])
        ->call('create')
        ->assertHasFormErrors(['published_at']);

    expect(LegalDocument::query()->count())->toBe(0);
});

it('no se puede publicar dos veces la misma versión de un documento', function (): void {
    $this->actingAs(responsableLegal());
    documentoLegal('tos');

    livewire(CreateLegalDocument::class)
        ->fillForm(['kind' => 'tos', 'version' => 'v1', 'published_at' => now(), 'body_md' => 'x'])
        ->call('create')
        ->assertHasFormErrors(['version']);
});

it('marcar la aprobación del responsable pide nota, publica el texto y deja traza', function (): void {
    $cesar = responsableLegal();
    $this->actingAs($cesar);
    documentoLegal('privacy');
    $tos = documentoLegal('tos', aprobado: false);

    livewire(ViewLegalDocument::class, ['record' => $tos->getRouteKey()])
        ->assertSee('Aprobación del responsable')
        ->assertDontSee('abogado')
        ->assertActionExists('aprobar', fn (Action $accion): bool => str_contains((string) $accion->getModalDescription(), 'apruebas como responsable'))
        ->callAction('aprobar', data: ['nota' => 'Aprobado por César como responsable, en el panel'])
        ->assertHasNoActionErrors();

    $tos->refresh();

    expect($tos->aprobado())->toBeTrue()
        ->and($tos->approved_by_user_id)->toBe($cesar->id)
        ->and(app(TextosLegales::class)->pendientes())->toBe([])
        ->and(DB::table('activity_log')->where('description', 'legal_document.approve')->count())->toBe(1);
});

it('una versión ya aprobada no ofrece aprobar de nuevo', function (): void {
    $this->actingAs(responsableLegal());
    $tos = documentoLegal('tos');

    livewire(ViewLegalDocument::class, ['record' => $tos->getRouteKey()])
        ->assertActionHidden('aprobar');
});

it('super_admin aprueba, pero no edita ni borra', function (): void {
    $cesar = User::factory()->create();
    Role::findOrCreate('super_admin', 'web');
    $cesar->assignRole('super_admin');
    $this->actingAs($cesar);
    $tos = documentoLegal('tos', aprobado: false);

    expect(LegalDocumentResource::getDeleteAuthorizationResponse($tos)->denied())->toBeTrue()
        ->and(LegalDocumentResource::getEditAuthorizationResponse($tos)->denied())->toBeTrue()
        ->and(LegalDocumentResource::canEdit($tos))->toBeFalse();

    livewire(ViewLegalDocument::class, ['record' => $tos->getRouteKey()])
        ->assertActionDoesNotExist('edit')
        ->assertActionDoesNotExist('delete')
        ->assertActionVisible('aprobar')
        ->callAction('aprobar', data: ['nota' => 'Aprobado por César como super_admin'])
        ->assertHasNoActionErrors();

    expect($tos->refresh()->aprobado())->toBeTrue()
        ->and(fn () => $tos->refresh()->delete())->toThrow(LogicException::class)
        ->and(LegalDocument::query()->whereKey($tos->id)->exists())->toBeTrue();
});

it('quien ve los textos pero no tiene update_legal_document no puede aprobar desde el panel', function (): void {
    $lector = User::factory()->create();
    foreach (['access_panel_admin', 'view_any_legal_document', 'view_legal_document'] as $permiso) {
        Permission::findOrCreate($permiso, 'web');
    }
    $lector->givePermissionTo(['access_panel_admin', 'view_any_legal_document', 'view_legal_document']);
    $tos = documentoLegal('tos', aprobado: false);
    $this->actingAs($lector);

    livewire(ViewLegalDocument::class, ['record' => $tos->getRouteKey()])
        ->assertActionHidden('aprobar');

    expect($tos->refresh()->aprobado())->toBeFalse()
        ->and($lector->can('update', $tos))->toBeFalse()
        // La acción también se niega sola, aunque alguien la deje visible.
        ->and(LegalDocumentResource::accionAprobar()->record($tos)->isAuthorized())->toBeFalse();
});

it('sin permiso no se ve el recurso ni se puede aprobar, y nadie puede borrar', function (): void {
    $otro = User::factory()->create();
    Permission::findOrCreate('access_panel_admin', 'web');
    $otro->givePermissionTo('access_panel_admin');
    $tos = documentoLegal('tos', aprobado: false);

    expect($otro->can('viewAny', LegalDocument::class))->toBeFalse()
        ->and($otro->can('update', $tos))->toBeFalse()
        ->and(responsableLegal()->can('delete', $tos))->toBeFalse()
        ->and(LegalDocumentResource::canEdit($tos))->toBeFalse();

    $this->actingAs(responsableLegal());

    expect(LegalDocumentResource::getDeleteAuthorizationResponse($tos)->denied())->toBeTrue()
        ->and(LegalDocumentResource::getDeleteAnyAuthorizationResponse()->denied())->toBeTrue()
        ->and(LegalDocumentResource::getEditAuthorizationResponse($tos)->denied())->toBeTrue();

    Permission::findOrCreate('delete_legal_document', 'web');
    $conDelete = responsableLegal();
    $conDelete->givePermissionTo('delete_legal_document');

    expect($conDelete->can('delete', $tos))->toBeFalse()
        ->and(method_exists(\App\Policies\LegalDocumentPolicy::class, 'delete'))->toBeFalse()
        ->and(method_exists(\App\Policies\LegalDocumentPolicy::class, 'deleteAny'))->toBeFalse();

    $this->actingAs($otro)->get(LegalDocumentResource::getUrl('index'))->assertForbidden();

    // Candado del menú (CLAUDE.md del repo): sin permiso tampoco aparece en la navegación.
    // El escritorio está excluido de Shield (config/filament-shield.php:107-112): cualquiera con acceso al panel lo abre.
    expect(LegalDocumentResource::canAccess())->toBeFalse();
    $this->actingAs($otro)->get(\Filament\Facades\Filament::getPanel('admin')->getUrl())->assertOk()->assertDontSee('Textos legales');
});

it('con permiso, el recurso aparece en el menú del panel', function (): void {
    $this->actingAs(responsableLegal());

    expect(LegalDocumentResource::canAccess())->toBeTrue();
    $this->get(\Filament\Facades\Filament::getPanel('admin')->getUrl())->assertOk()->assertSee('Textos legales');
});
```

**Rojo:**
```
~/bin/carga-segura cl-4-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_legal tests/Feature/Legal/TextosLegalesPanelTest.php
```

**Verificación:**
```
~/bin/carga-segura cl-4 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_legal tests/Feature/Legal tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/NomenclaturaPermisosShieldTest.php tests/Feature/NingunPermisoHuerfanoTest.php tests/Feature/PoliciesDelPanelTest.php tests/Feature/ConvencionPermisosPanelTest.php tests/Feature/ArquitecturaDelPanelTest.php
```

**Cambios autorizados en una prueba existente:**
- `tests/Feature/PoliciesCubrenTodoTest.php:106` pasa de `toHaveCount(8, …)` a `toHaveCount(9, …)`, con el mismo mensaje.
- El comentario de `:155-156` queda, literal:
  - `:155` → `    // ya no pasan por acá, ver el reject() de arriba), con las nueve`
  - `:156` → `    // policies locales que siguen.`

**Archivos del commit:** `config/filament-shield.php app/Filament/Resources/LegalDocumentResource.php app/Filament/Resources/LegalDocumentResource app/Policies/LegalDocumentPolicy.php tests/Feature/Legal/TextosLegalesPanelTest.php tests/Feature/PoliciesCubrenTodoTest.php`

**Rutas de Pint:** las mismas.

**Commit:** `feat(legal): el panel publica versiones y marca la aprobación del responsable`

## Tarea 5: `/legal/*` público en el dominio de la API (rol `api` y gateway) — CUMPLIDA (`38e069d`, no se rehace)

**Por qué:** en el despliegue real lo único público es cloudflared → gateway → contenedor `api`. `FronteraDeRol.php:35` responde 404 en el rol `api` a todo lo que no sea `/api/v1/*` ni las sondas. Decisión del coordinador: se abre **solo lectura** de `/legal/*` en el rol `api`, y las dos URLs vigentes se agregan a las rutas sin firma de sesión del gateway.

**Requisito previo al despliegue:** la imagen de `HEFESTO_GW_IMAGEN` tiene que venir de un commit de hefesto-scaffold que contenga `3c5be9da`. La imagen de `8bbed33` lo cumple.

**Criterio tras desplegar (lo corren César o el arquitecto, no el constructor):**
- `curl -s -o /dev/null -w "%{http_code}\n" https://<dominio-api>/legal/terminos` imprime `200`;
- el mismo comando sobre `/legal/terminos/v1` imprime `401` o `403`.

**`app/Http/Middleware/FronteraDeRol.php`:**
- La línea del rol `api` pasa a, literal: `'api' => $request->is($api, $api.'/*', 'healthz', 'readyz', 'up') || $this->esLegalPublica($request),`
- Método nuevo al final de la clase, literal:
  ```php
  /**
   * Términos y privacidad: lo único del sitio que el rol api sirve, y solo para
   * leer. Son públicos en el dominio de la API porque es lo único que la isla
   * expone (docker-compose.endurecido.yml); el resto de routes/sitio.php sigue
   * siendo 404 acá.
   */
  private function esLegalPublica(Request $request): bool
  {
      // El método real, el mismo que firma ExigirPuertaDelGateway (sin _method ni X-HTTP-Method-Override).
      return in_array($request->getRealMethod(), ['GET', 'HEAD'], true)
          && $request->is('legal/terminos', 'legal/privacidad', 'legal/terminos/*', 'legal/privacidad/*');
  }
  ```
- En el docblock de la clase, la viñeta del rol `api` suma: «y, solo GET/HEAD, `/legal/terminos`, `/legal/privacidad` y sus versiones».

**`docker-compose.endurecido.yml:214`:**
- Al final de `HEFESTO_GW_UNSIGNED_ROUTES` se agrega `,public GET /legal/terminos,public GET /legal/privacidad`.
- El comentario de `:210-213` suma la línea: «Públicas de lectura: los términos y la privacidad vigentes (routes/sitio.php, sitio.legal.*), servidos en el dominio de la API.»

**`README-despliegue.md`:**
- `:321`: `(solo /api/v1/*)` → `(solo /api/v1/* y GET de /legal/*)`.
- `:327-328`: se agrega `` y, solo GET/HEAD, `/legal/terminos`, `/legal/privacidad` y sus versiones ``.
- `:557`: «las seis rutas de abajo» → «las ocho rutas de abajo».
- Después de `:568`, el párrafo «Rutas públicas de lectura: …», con el texto que ya quedó en `38e069d`.

**Cambios autorizados en pruebas existentes:**
- `tests/Feature/GatewayDeCalifyEnElComposeTest.php:76-93`: el título, la lista esperada y los nombres esperados suman los dos textos legales vigentes.
- `tests/Feature/Calify/RutasDeCobroDetrasDelGatewayTest.php`:
  - constante nueva `RUTAS_LEGALES_PUBLICAS`;
  - nueva condición en `:34`;
  - el docblock de `rutasCalifySinSesion()` suma los dos textos legales.

**Prueba nueva, literal:** `tests/Feature/Legal/LegalEnElRolApiTest.php`

```php
<?php

use Illuminate\Foundation\Testing\RefreshDatabase;
use Symfony\Component\Yaml\Yaml;
use Tests\Support\FirmaDeGateway;

/**
 * En la isla, lo único público es el contenedor api detrás del gateway: los
 * textos legales se sirven ahí, solo para leer, sin sesión ni cookies.
 */
uses(RefreshDatabase::class);

// Hora fija: las fechas d-m-Y y los «vigente desde» no dependen del reloj (.ai/rules/tests.md:40-41).
beforeEach(fn () => $this->travelTo(now()->setTime(12, 0)));

it('en el rol api, términos y privacidad responden con el texto aprobado, sin cookies y con CSP', function () {
    FirmaDeGateway::configurar();
    documentoLegal('tos', cuerpo: "# Términos\n\nTexto aprobado de términos.");
    documentoLegal('privacy', cuerpo: "# Política\n\nTexto aprobado de privacidad.");

    $respuestas = [
        $this->get('/legal/terminos', FirmaDeGateway::cabeceras('GET', '/legal/terminos'))->assertOk()->assertSee('Texto aprobado de términos.'),
        $this->get('/legal/privacidad', FirmaDeGateway::cabeceras('GET', '/legal/privacidad'))->assertOk()->assertSee('Texto aprobado de privacidad.'),
        $this->get('/legal/terminos/v1', FirmaDeGateway::cabeceras('GET', '/legal/terminos/v1'))->assertOk(),
    ];

    foreach ($respuestas as $respuesta) {
        expect($respuesta->headers->getCookies())->toBe([])
            ->and($respuesta->headers->get('Content-Security-Policy'))->not->toBeNull();
    }
});

it('en el rol api y en producción, una versión concreta sin aprobar no existe', function () {
    FirmaDeGateway::configurar();
    app()->detectEnvironment(fn () => 'production');
    documentoLegal('tos', version: 'v1');
    documentoLegal('tos', version: 'v2', aprobado: false);

    $this->get('/legal/terminos/v2', FirmaDeGateway::cabeceras('GET', '/legal/terminos/v2'))->assertNotFound();
    // v1 responde: el 404 de v2 sale del controlador, no de la frontera del rol.
    $this->get('/legal/terminos/v1', FirmaDeGateway::cabeceras('GET', '/legal/terminos/v1'))->assertOk();
});

it('en el rol api y en producción, sin aprobación, la página no muestra el texto', function () {
    FirmaDeGateway::configurar();
    app()->detectEnvironment(fn () => 'production');
    documentoLegal('privacy', aprobado: false, cuerpo: "# Política\n\nTexto del borrador con nota interna.");

    $this->get('/legal/privacidad', FirmaDeGateway::cabeceras('GET', '/legal/privacidad'))
        ->assertOk()
        ->assertSee('en revisión')
        ->assertDontSee('nota interna');
});

it('el rol api sigue cerrado para el resto del sitio y para escribir en /legal', function () {
    FirmaDeGateway::configurar();
    documentoLegal('tos');

    foreach (['/', '/robots.txt', '/sitemap.xml', '/legal', '/legal/otra', '/admin'] as $ruta) {
        $this->get($ruta, FirmaDeGateway::cabeceras('GET', $ruta))->assertNotFound();
    }

    $this->post('/legal/terminos', [], FirmaDeGateway::cabeceras('POST', '/legal/terminos', '[]'))->assertNotFound();
});

it('en el rol api, /legal/* sin la firma del gateway se rechaza', function () {
    FirmaDeGateway::configurar();
    documentoLegal('tos');

    $this->get('/legal/terminos')->assertForbidden();
});

it('las rutas legales tienen límite de peticiones', function () {
    foreach (['sitio.legal.terminos', 'sitio.legal.terminos.version', 'sitio.legal.privacidad', 'sitio.legal.privacidad.version'] as $nombre) {
        expect(app('router')->getRoutes()->getByName($nombre)?->gatherMiddleware())->toContain('throttle:legal');
    }
});

it('el gateway deja pasar sin sesión solo el GET de los dos textos vigentes', function () {
    $rutas = explode(',', (string) Yaml::parseFile(base_path('docker-compose.endurecido.yml'))['services']['gateway']['environment']['HEFESTO_GW_UNSIGNED_ROUTES']);

    expect(array_values(array_filter($rutas, fn (string $r): bool => str_contains($r, '/legal'))))
        ->toBe(['public GET /legal/terminos', 'public GET /legal/privacidad']);
});
```

**Rojo:**
```
~/bin/carga-segura cl-5-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_legal tests/Feature/Legal/LegalEnElRolApiTest.php
```

**Verificación:**
```
~/bin/carga-segura cl-5 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_legal tests/Feature/Legal tests/Feature/FronteraDeRolTest.php tests/Feature/PuertaDelGatewayTest.php tests/Feature/GatewayDeCalifyEnElComposeTest.php tests/Feature/DocumentacionDelGatewayDeCalifyTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/PruebaPuntaAPuntaComposeTest.php tests/Feature/Calify/RutasDeCobroDetrasDelGatewayTest.php tests/Feature/Calify/RlsDeLasRutasTest.php tests/Feature/Sitio
```

**Archivos del commit:** `app/Http/Middleware/FronteraDeRol.php docker-compose.endurecido.yml README-despliegue.md tests/Feature/Legal/LegalEnElRolApiTest.php tests/Feature/GatewayDeCalifyEnElComposeTest.php tests/Feature/Calify/RutasDeCobroDetrasDelGatewayTest.php`

**Rutas de Pint:** `app/Http/Middleware/FronteraDeRol.php tests/Feature/Legal/LegalEnElRolApiTest.php tests/Feature/GatewayDeCalifyEnElComposeTest.php tests/Feature/Calify/RutasDeCobroDetrasDelGatewayTest.php`

**Commit:** `feat(legal): términos y privacidad públicos en el dominio de la API, solo lectura`

## Tarea 6: el menú del panel no se filtra entre peticiones bajo Octane (resuelve los puntos `[REPETIDO]` de revision-2)

**Esta es la ÚNICA tarea que se construye en esta ronda.** Solo se modifica **un archivo**: `tests/Feature/Legal/TextosLegalesPanelTest.php`. No se toca código de producción, ni el borrador, ni ningún otro archivo.

**Paso 0 (comprobación inicial):** registrar con `verificar.sh 6` este comando, que debe salir 0 (el borrador sigue como lo dejó `452cff3`; el punto 1 queda resuelto en «Cambios al plan»):

```
git diff --exit-code 38e069d -- resources/legal/borradores
```

Si sale distinto de 0, alguien tocó el borrador: `bloqueo.md` y detenerse. **No revertir la línea 30.**

**Paso 1 (comentario sobre la partición, sin cambiar aserciones):** en `tests/Feature/Legal/TextosLegalesPanelTest.php`, justo antes de la línea `it('con permiso, el recurso aparece en el menú del panel', function (): void {`, insertar estas tres líneas literales:

```php
// Un usuario por prueba: en las pruebas, dos peticiones de un mismo test comparten el NavigationManager
// (scoped, FilamentServiceProvider.php:88-90) y la segunda reutiliza el menú que montó la primera.
// Bajo Octane cada petición lo vuelve a montar: lo prueba «bajo Octane el menú se arma por petición…».
```

**Paso 2 (rojo):** al FINAL del archivo, después del `});` que cierra «con permiso, el recurso aparece en el menú del panel», agregar una línea en blanco y este bloque literal. Esta versión todavía **no** tiene el vaciado de instancias:

```php
it('bajo Octane el menú se arma por petición: no se filtra de un usuario con permiso a uno sin él', function (): void {
    $otro = User::factory()->create();
    Permission::findOrCreate('access_panel_admin', 'web');
    $otro->givePermissionTo('access_panel_admin');
    $url = Filament::getPanel('admin')->getUrl();

    $this->actingAs(responsableLegal())->get($url)->assertOk()->assertSee('Textos legales');

    $this->actingAs($otro)->get($url)->assertOk()->assertDontSee('Textos legales');
});
```

Antes de correrlo, comprobar que el archivo ya importa `Filament` y `User`:
- `command grep -n "^use Filament\\\\Facades\\\\Filament;" tests/Feature/Legal/TextosLegalesPanelTest.php` debe imprimir una línea;
- `command grep -n "^use App\\\\Models\\\\User;" tests/Feature/Legal/TextosLegalesPanelTest.php` debe imprimir una línea.

Si falta `use Filament\Facades\Filament;`, agregarlo en orden alfabético entre los `use` del inicio. No se agrega ningún otro `use`.

Registrar el rojo:

```
~/bin/carga-segura cl-6-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_legal tests/Feature/Legal/TextosLegalesPanelTest.php --filter=Octane
```

**Salida esperada del rojo:**
- código distinto de 0 y `1 failed`;
- el fallo está en la última línea de la prueba (`assertDontSee`) y el mensaje menciona `Textos legales`.

Así se reproduce el efecto de las pruebas: sin vaciar las instancias, la segunda petición reutiliza el menú de la primera.
- **Si el rojo sale 0:** NO seguir. Escribir en `bloqueo.md` la salida completa y detenerse.
- **Si falla por otro motivo** (por ejemplo un 403 o un `assertOk`): igual, `bloqueo.md` y detenerse.

**Paso 3 (verde):** en la prueba nueva, entre la línea `    $this->actingAs(responsableLegal())->get($url)->assertOk()->assertSee('Textos legales');` y la línea en blanco que la sigue, insertar este bloque literal, precedido de una línea en blanco:

```php
    // Octane atiende cada petición en un clon de la aplicación y lo vacía al terminar
    // (vendor/laravel/octane/src/Worker.php:75 y :108), y además olvida las instancias scoped
    // (FlushTemporaryContainerInstances.php:18-19, registrado en config/octane.php:108-110).
    // Las pruebas no lo hacen entre dos peticiones de un mismo test: aquí se hace igual que Octane.
    app()->forgetScopedInstances();
```

La prueba queda, completa y literal:

```php
it('bajo Octane el menú se arma por petición: no se filtra de un usuario con permiso a uno sin él', function (): void {
    $otro = User::factory()->create();
    Permission::findOrCreate('access_panel_admin', 'web');
    $otro->givePermissionTo('access_panel_admin');
    $url = Filament::getPanel('admin')->getUrl();

    $this->actingAs(responsableLegal())->get($url)->assertOk()->assertSee('Textos legales');

    // Octane atiende cada petición en un clon de la aplicación y lo vacía al terminar
    // (vendor/laravel/octane/src/Worker.php:75 y :108), y además olvida las instancias scoped
    // (FlushTemporaryContainerInstances.php:18-19, registrado en config/octane.php:108-110).
    // Las pruebas no lo hacen entre dos peticiones de un mismo test: aquí se hace igual que Octane.
    app()->forgetScopedInstances();

    $this->actingAs($otro)->get($url)->assertOk()->assertDontSee('Textos legales');
});
```

**Verificación** (cada línea es una llamada aparte con `verificar.sh 6`, en este orden):

```
~/bin/carga-segura cl-6 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_legal tests/Feature/Legal tests/Unit/NoPromesaDeConocimientoCeroTest.php
~/bin/carga-segura cl-6-mdb -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=mariadb TEST_AISLADO_DB=calify-fit-api-app-mariadb ./tools/dev/test-aislado.sh calify_legal_mdb tests/Feature/Legal/TextosLegalesPanelTest.php
git diff --exit-code 38e069d -- resources/legal/borradores
git diff --stat 38e069d -- . ":(exclude).superpowers"
```

**Salida esperada:**
- **`cl-6`:** código 0, sin `failed`. Incluye la prueba nueva, las 10 del panel y `NoPromesaDeConocimientoCeroTest`, que pasa con el borrador adoptado.
- **`cl-6-mdb`:** código 0. Si el contenedor MariaDB no está corriendo (`docker inspect -f '{{.State.Running}}' calify-fit-api-app-mariadb` ≠ `true`), se omite y se anota en el mensaje del commit; la corre el arquitecto en la final.
- **`git diff --exit-code … borradores`:** código 0, sin salida.
- **`git diff --stat`:** muestra **solo** `tests/Feature/Legal/TextosLegalesPanelTest.php`. Si aparece cualquier otro archivo: `bloqueo.md`.

Después: `cl-6-pint`, `cl-6-post` y `cl-6-stan`, según «Cómo se registra la evidencia».

**Criterios de aceptación (verificables):**
1. `tests/Feature/Legal/TextosLegalesPanelTest.php` contiene la prueba «bajo Octane el menú se arma por petición…» exactamente como en el Paso 3, y el comentario de tres líneas del Paso 1.
2. `verificacion.txt` tiene `cl-6-rojo` con código ≠ 0 y un fallo de `assertDontSee` sobre `Textos legales`, seguido de `cl-6`, `cl-6-post` y `cl-6-stan` con código 0.
3. `git diff --exit-code 38e069d -- resources/legal/borradores` sale 0: la línea 30 queda como la adoptó el arquitecto.
4. El commit de la tarea toca un solo archivo, y ninguna aserción existente del archivo cambia.
5. No existe un `bloqueo.md` nuevo por los puntos 1 y 2 de revision-2.

**Archivos del commit:** `tests/Feature/Legal/TextosLegalesPanelTest.php`

**Rutas de Pint:** `tests/Feature/Legal/TextosLegalesPanelTest.php`

**Commit:** `test(legal): el menú del panel no se filtra entre peticiones bajo Octane` (cuerpo: «Vacía las instancias scoped como Octane entre dos usuarios; deja constancia de por qué el candado del menú va en dos pruebas. La línea 30 del borrador de privacidad la adopta el arquitecto en el plan.»)

## Fuera de alcance

- **Rehacer, revertir o reformatear las Tareas 1 a 5.** En particular, revertir `resources/legal/borradores/politica-privacidad.md:30` o tocar `NoPromesaDeConocimientoCeroTest` y su lista de exclusión.
- **Aceptación en el registro:** `POST /api/v1/auth/register` (`AuthController.php:72-78`) no pide aceptar términos y privacidad. Es otro carril. `[REVISAR CÉSAR]`
- **Enlaces desde la app `calify-fit`:** otro carril, en ese repo.
- **Contenido de los borradores:** las decisiones marcadas `[REVISAR CÉSAR]` se resuelven antes de aprobar, publicando la v1 corregida en el panel.
- **Publicación en producción (runbook):** `legal:cargar-borradores` se niega a correr en producción. César publica la v1 en el panel y la aprueba como `super_admin`.
- **Traza de publicación:** `activity_log` (log `legal`) se poda a los 365 días. Conservarla más tiempo es otro carril. `[REVISAR CÉSAR]`
- **Permisos sin dueño fuera de `super_admin`:** es a propósito. `[REVISAR CÉSAR]`
- **Sitemap de `/legal/*`:** no se registra mientras no haya versiones aprobadas. `[REVISAR CÉSAR]`
- **Estilos y versiones por el dominio de la API:** otro carril, en el gateway de `hefesto-scaffold`. `[REVISAR CÉSAR]`
- **Portada:** sigue con los textos del molde (`config/sitio.php`).
- **Cambiar la configuración de Octane o de Filament** para la navegación: el comportamiento en producción ya es correcto, y la Tarea 6 solo lo prueba.

## Verificación final (la registra el arquitecto)

```
~/bin/carga-segura cl-final -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_legal
~/bin/carga-segura cl-final-mdb -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=mariadb TEST_AISLADO_DB=calify-fit-api-app-mariadb ./tools/dev/test-aislado.sh calify_legal_mdb tests/Feature/Legal
~/bin/carga-segura cl-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
~/bin/carga-segura cl-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test
~/bin/carga-segura cl-rtf -- red-team-fuzzer --base 7f70a5d .
~/bin/carga-segura cl-upd -- universal-pattern-detector --with-semgrep .
git diff --exit-code 7f70a5d -- composer.json composer.lock package.json package-lock.json
```

**Verificación de interfaz (la hace el arquitecto):**
- capturas de `/legal/privacidad` (aprobada y en borrador) y del detalle del panel con el modal de aprobación, en escritorio y móvil, claro y oscuro;
- contraste del texto y de los enlaces del pie;
- recorrido por teclado del modal (foco atrapado y cierre con `Esc`) y de la tabla desplazable;
- axe sin violaciones serias ni críticas.

PLAN_LISTO
