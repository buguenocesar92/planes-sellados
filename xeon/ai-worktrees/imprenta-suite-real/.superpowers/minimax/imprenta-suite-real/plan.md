# Plan `imprenta-suite-real` (hefesto-app-imprenta): G1 a G3 salen de la lista de fallos conocidos y la CI vuelve a ser un verde real

**Roles (6-dic):**
- Arquitecto: dev-c9 (Opus).
- Constructor: MiniMax (zona NO sensible).
- Revisor: MiniMax meticuloso.
- Crítica: Opus, como último recurso. agy está vetado desde el arnés, DeepSeek no envió y Copilot no respondió. Sus 11 objeciones están incorporadas.

**Base y entorno:**
- Base: `origin/develop` en `7ce54896`.
- Rama: `bugfix/suite-real-imprenta`.
- Worktree: `/home/cesar/ai-worktrees/imprenta-suite-real`, abreviado `W`.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Sellado
Con ARQ_CRITICA_PLAN=0 (6-dic): la crítica de Opus (critica-plan.md, veredicto OBJECIONES, 11 puntos) ya está incorporada en este texto; no se repite la ronda para gastar lo mínimo de Claude.

## Diagnóstico

### Cómo se compara la suite
La CI (`.github/workflows/ci.yml:102-108`) compara PHPUnit con `api/tests/fallos-conocidos.txt` usando `herramientas/comparar_resultados.py`. Sale verde con **30 de 50 pruebas fallando**.

### G3 (3 pruebas): defecto real de producto
- `api/app/…/DesgloseDeMerma.php:54` declara `conPorcentajeReal(float …)`, pero `CalculadoraDeMerma` le pasa `null` cuando no hay corrida medida.
- La propiedad (`:39`, `?float $porcentajeReal = null`) y `toArray()` (`:76`) ya admiten `null`. Solo está mal la firma y el docblock de `:32`.
- `CalculadoraDeMermaTest` no toca la base: su `setUp` (`:27-32`) solo instancia la clase.

### G1 (8 pruebas): `CalculadoraDeConsumoTest` escribe en tablas con RLS sin empresa
- `:48` crea `Plancha::factory()->deReferencia()->create()` sin `de()`.
- `:211-216` crea `Papel` sin contexto.
- `planchas` y `papeles` tienen RLS (migración `…000014:42-43`).
- La calculadora solo lee relaciones (comentario en `:218-220`).

### G2 (17 pruebas): fábricas que cruzan empresas
- Varias pruebas ya fijan la empresa con `comoEmpresa` (`AislamientoDeDatosTest.php:63-65`). Aun así fallan por las fábricas.
- `PedidoFactory::definition()` crea `cliente_id => Cliente::factory()` (`PedidoFactory.php:26`), y ese cliente nace con otro `Tenant::factory()` (`ClienteFactory.php:22`). `de()` (`:35-38`) solo reasigna `tenant_id`, así que la RLS de `clientes` (`000014:89-90`) rechaza el insert.
- Lo mismo pasa con:
  - `PapelFactory::de()`: deja `plancha_id => Plancha::factory()` en otra empresa (`PapelFactory.php:30,44-47`);
  - `PruebaFactory`: usa `PedidoItem::factory()` (`:24`), pero no existe `PedidoItemFactory.php`;
  - `EntregaParcialTest.php:64`.

### G4 (2 pruebas): NO es del harness, es de la base (zona sensible)
- `la_funcion_de_contexto_falla_cerrado…`: `app_tenant_id()` hace `NULLIF(current_setting('app.tenant_id', true), '')::uuid` (`000014:68`). Sin contexto devuelve `NULL` y no lanza la excepción que la prueba espera.
- `no_se_puede_insertar_una_fila_de_otra_empresa…`: la política solo exige `tenant_id = app_tenant_id()` (`000014:90`), y la foránea es simple: `cliente_id → clientes.id` (`000006:61-64`). Las foráneas no pasan por la RLS, así que **un pedido de la empresa A puede apuntar a un cliente de la empresa B**. Es un defecto real de aislamiento; falta una foránea compuesta `(tenant_id, cliente_id)`.
- No se toca en este plan.

### Conocido y fuera de este plan
Los controladores que llaman `$this->authorize` responden 500, porque el `Controller` base del esqueleto no trae `AuthorizesRequests`. Es el paso 2, zona sensible, y espera a Codex.

## Patrones de diseño (Refactoring Guru)
No aplica: se corrigen pruebas, fábricas y un tipo anulable.

## Datos de cliente: no
Solo fábricas y la base efímera del runner de GitHub.

## Tarea 0: dependencias instaladas
```bash
bash $S/verificar.sh imprenta-suite-real 0 'bash /home/cesar/ai-worktrees/imprenta-suite-real/scripts/install-ci.sh api && php -r "exit(version_compare(PHP_VERSION,\"8.4.1\",\">=\")?0:1);" && php -v'
```
Si falla, escribe `bloqueo.md` y detente.

## Tarea 1: G3, la merma real sin corrida medida es `null` (defecto real)
Las 3 pruebas de G3 son el test de aceptación y no se editan.

**Rojo** (solo vale si el fallo es el `TypeError`):
```bash
bash $S/verificar.sh imprenta-suite-real 1 --rojo 'out=$(env -C /home/cesar/ai-worktrees/imprenta-suite-real/api php vendor/bin/phpunit --filter CalculadoraDeMermaTest 2>&1); echo "$out"; ! printf "%s" "$out" | command grep -q "TypeError"'
```

**Fix** (solo esto):
- `DesgloseDeMerma.php:54` pasa a `public function conPorcentajeReal(?float $porcentajeReal): self`.
- El docblock de `:32` pasa a `float|null`.
- Borra las 3 líneas de G3 (y su encabezado) de `fallos-conocidos.txt`.

**Verde:**
```bash
bash $S/verificar.sh imprenta-suite-real 1 'env -C /home/cesar/ai-worktrees/imprenta-suite-real/api php vendor/bin/phpunit --filter CalculadoraDeMermaTest'
```

**Commit:** `API: la merma real sin corrida medida queda null en vez de romper el desglose`.

## Tarea 2: G1 y G2, las pruebas y las fábricas respetan la empresa

### G1
Las pruebas de `CalculadoraDeConsumoTest` dejan de escribir en la base:
- usan `->make()` con `id` asignado a mano y relaciones con `setRelation`;
- no cambia lo que afirma cada prueba.

Verde local, sin PostgreSQL:
```bash
bash $S/verificar.sh imprenta-suite-real 2 'env -C /home/cesar/ai-worktrees/imprenta-suite-real/api php vendor/bin/phpunit --filter CalculadoraDeConsumoTest'
```

### G2: se permite editar `api/database/factories/*.php` solo para esto
- Las foráneas por defecto de una fábrica quedan en la misma empresa que `de(Tenant $t)`:
  - `PedidoFactory::de()` asigna `'cliente_id' => Cliente::factory()->de($t)`;
  - `PapelFactory::de()` hace lo mismo con `plancha_id`.
- Se crea `PedidoItemFactory.php` si `PruebaFactory` lo necesita.
- Donde una prueba cree filas sin contexto, se agrega a `tests/TestCase.php` este helper literal:
  ```php
  protected function fijarEmpresa(string $tenantId): void
  {
      \Illuminate\Support\Facades\DB::selectOne("SELECT set_config('app.tenant_id', ?, false)", [$tenantId]);
  }
  ```
  Se llama en el `setUp` de cada clase afectada o en cada prueba, **nunca** en `Tests\TestCase::setUp`.

### Prohibido en esta tarea
- `ContextoTenant::VARIABLE` y cualquier cambio en `app/Services/Tenancy/*`.
- Agregar `RefreshDatabase` a la base `TestCase`.
- Conectar como superusuario, usar `BYPASSRLS` o desactivar RLS.
- Tocar políticas, funciones o migraciones.
- Fijar un contexto inválido para forzar una excepción.
- Si una prueba solo pasa así, va a `bloqueo.md`.

### Cierre de la tarea
- Borra de `fallos-conocidos.txt` cada línea de G1 y G2 cuya causa arreglaste.
- `php -l` de todo lo tocado, incluidos los archivos sin rastrear:
```bash
bash $S/verificar.sh imprenta-suite-real 2 'for f in $( (git -C /home/cesar/ai-worktrees/imprenta-suite-real diff --name-only origin/develop -- api; git -C /home/cesar/ai-worktrees/imprenta-suite-real ls-files -m -o --exclude-standard -- api) | sort -u | command grep "\.php$"); do php -l /home/cesar/ai-worktrees/imprenta-suite-real/$f || exit 1; done'
```

**Commit:** `Pruebas: las fábricas y las pruebas crean sus filas dentro de la misma empresa`.

## Tarea 3: G4 se documenta, no se arregla
1. Escribe `.superpowers/minimax/imprenta-suite-real/bloqueo-g4.md` con las dos causas del diagnóstico (`000014:68`; `000006:61-64` sin foránea compuesta). No es un bloqueo de este plan: es un hallazgo para la zona sensible.
2. En `fallos-conocidos.txt` y en `docs/ESTADO-REAL.md`, reemplaza el comentario de G4 («RefreshDatabase… sin diagnosticar») por las dos causas reales y la frase «zona sensible: espera a Codex».
3. Las 2 líneas de G4 se quedan en la lista.
4. No toques el harness ni la base por G4.

**Commit:** `Pruebas: documenta la causa real de los dos fallos de aislamiento (función de contexto y foránea simple)`.

## Tarea 4: lo que destape la suite completa (se repite hasta el criterio de cierre)
Tras cada push, el coordinador pega el log del job `api` en `.superpowers/minimax/imprenta-suite-real/ci-log.txt`. Para cada prueba que falle o sobre:
- **Defecto de la prueba o de una fábrica:** arréglalo, con las prohibiciones de la Tarea 2.
- **Defecto de producto no sensible:** escribe un test rojo que lo reproduzca y aplica el fix mínimo.
- **Falla con un 500 por `$this->authorize`:** va a un grupo nuevo `# G5` («paso 2: AuthorizesRequests en el Controller base, espera a Codex»). Cada línea de G5 cita en `reporte.md` el fragmento de `ci-log.txt` con `Call to undefined method …::authorize()` o el 500 equivalente. Sin esa cita no entra.
- **Toca auth, pagos, cifrado, aislamiento o datos personales:** `bloqueo.md`.

Actualiza la tabla de `docs/ESTADO-REAL.md` con los números reales. No agregues a la lista ninguna otra línea.

## Tarea final: alcance y escáneres
```bash
bash $S/verificar.sh imprenta-suite-real final 'red-team-fuzzer /home/cesar/ai-worktrees/imprenta-suite-real'
bash $S/verificar.sh imprenta-suite-real final 'universal-pattern-detector --with-semgrep /home/cesar/ai-worktrees/imprenta-suite-real'
bash $S/verificar.sh imprenta-suite-real final 'f=/home/cesar/ai-worktrees/imprenta-suite-real/api/tests/fallos-conocidos.txt; ! command grep -qE "^Tests.(Unit.Calculadora|Feature.(Entregas|Pruebas))" $f && ! command grep -qE "una_empresa_no_ve_los_pedidos_de_otra|cada_empresa_ve_solo_sus_propias_filas" $f'
bash $S/verificar.sh imprenta-suite-real final 'test -z "$(git -C /home/cesar/ai-worktrees/imprenta-suite-real status --porcelain -- . ":!.superpowers")"'
```

**Criterio de cierre (evidencia remota, la toma el coordinador):** el job `api` del PR termina en success. Su log muestra `sin fallos nuevos` y una cantidad de pruebas que no pasan igual a las líneas que quedan en la lista: las 2 de G4 más las de G5 con su cita.

**Reporte** en `.superpowers/minimax/imprenta-suite-real/reporte.md`.

## Reglas del constructor
- Sin docker, `gh`, push ni red (salvo `composer`).
- Sin PostgreSQL local.
- `verificacion.txt` es de solo anexar.
- No edites lo que afirma una prueba para hacerla pasar.
- No toques `comparar_resultados.py`, el workflow ni este plan.
- Commits: primero `git add -- <rutas exactas>` y luego `git -c core.fsmonitor=false commit --only -- <rutas>`. Nunca `git add -A`.

## Fuera de alcance
- `AuthorizesRequests` (paso 2, Codex).
- G4: RLS, función de contexto y foráneas compuestas. Es zona sensible y espera a Codex.
- `npm run build` de la web y la lista de piezas de producción.
- PR, merge, release y despliegue: los hace el coordinador.

PLAN_LISTO
