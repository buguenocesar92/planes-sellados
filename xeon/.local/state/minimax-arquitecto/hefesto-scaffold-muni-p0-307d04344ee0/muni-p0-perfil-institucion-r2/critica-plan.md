Revisé el plan contra el código de develop: `AdminPanelProvider.php`, `EnsureVpnOrTunnelAccess.php`, `FronteraDeRol.php`, `Ingresar.php`, `bootstrap/app.php`, `phpunit.xml`, `ci.yml:1-40` y `Exclusiones.php`. También contra el plan anterior `-gh/plan.md` y la crítica de la ronda 5.

No pude abrir el contenido de los commits `a2860938` y `b2236078`: solo tengo lectura de archivos, sin git. Las citas a esos commits las contrasté con `-gh/plan.md`.

**Lo que está bien:**
- Las Tareas 1 a 4 incorporan las objeciones de la ronda 5.
- `Exclusiones::delArbolBase()->dejaAfuera()` existe (`Exclusiones.php:43,195`).
- `ci.yml:9-18` confirma `workflow_call` con solo `COMPOSER_GH_TOKEN`, `workflow_dispatch` y push solo a `main`. Por eso el rojo en `rojo/…` necesita `gh workflow run`, como dice el plan.
- En `production` simulado, el login de la Tarea 5 no lo cortan otros middleware:
  - la frontera VPN lee `config('headless.vpn_only_admin')`, que se fija al arrancar desde `phpunit.xml:31`, no desde el entorno;
  - `FronteraDeRol.php:33` y `CabecerasDeEndurecimiento.php` no dependen del entorno.

  Así, el rojo de la Tarea 5 lo produce de verdad el `brandName`.

**Objeciones:**

1. **Tarea 5, paso 3: no se da el texto original de la clausura, y la comprobación de `11` agregadas y `1` quitada depende de él.**
   - El plan dice «las 5 líneas desde `->brandName(function (): string {` hasta su `})`» (`a2860938:…:78-82`), pero no las copia.
   - El plan anterior mandaba otra cosa: una sola línea, `->brandName(fn (): string => PerfilInstitucion::actual()?->nombre_corto ?? 'Administración')` (`-gh/plan.md:617`).
   - El 11/1 solo sale si las líneas de apertura, línea en blanco, `return $perfil === null ? 'Administración' : $perfil->nombre_corto;` y `})` coinciden con `BLOQUE`. Si el `return` original es otro, por ejemplo `?->nombre_corto ?? …`, la verificación da otra cifra.
   - La regla de parar del constructor habla de contradicciones con «el código de develop», no de la rama vieja. El constructor no sabría qué hacer.
   - **Corrección:** en el paso 3, copiar las 5 líneas originales tal cual, medidas con `git show a2860938:app/Providers/Filament/AdminPanelProvider.php | sed -n '78,82p'`. Agregar: «si el archivo en HEAD no contiene ese bloque idéntico, para y escribe `bloqueo.md`». Sumar a `estatico5.py` una aserción de rojo con ese literal (en el rojo debe estar, en el verde ya no).

2. **Tarea 5, paso 1: el test se puede debilitar sin que nada lo detecte.**
   - `estatico5.py` solo comprueba los títulos de los dos `it(` (aserciones 1 y 2), y el commit 5a no tiene ninguna verificación propia.
   - Un constructor que quite `app()->detectEnvironment(fn () => 'production')` o `config(['institucion.tenant_id' => null])` deja un test que pasa con el código roto. El rojo en GitHub solo lo descubriría después de empujar.
   - **Corrección:**
     - En `estatico5.py`, guardar en `CASOS` el texto completo de los dos casos (con la línea en blanco inicial y la sangría real) y comprobar `assert TEST.endswith(CASOS)`.
     - En el verde de la Tarea 5, comprobar que el commit 5a solo agrega líneas: `test "$(git diff --numstat HEAD~2 HEAD~1 -- tests/Feature/Sitio/PieDelSitioTest.php | cut -f2)" = 0`. Ojo con `HEAD~2` y `HEAD~1`: cuando corre el verde, 5b todavía no existe, así que 5a es `HEAD`. Escribirlo con el SHA de 5a, guardado en la salida de `git rev-parse HEAD` tras el commit 5a, o, más simple, `git diff --numstat HEAD~1 HEAD -- tests/Feature/Sitio/PieDelSitioTest.php`, que debe dar `<n>\t0`.

3. **Tarea 5: el caso 1 no prueba que el nombre del panel sea «Administración», solo que esa palabra aparece en la página.**
   - Con el arreglo, `assertSee('Administración')` también pasaría si la palabra viniera de otro lado del login y el `brandName` devolviera otra cosa, por ejemplo `''` o el `tenant_id`.
   - La ronda 5 proponía comprobar directamente `getBrandName()`, y el plan no lo adoptó.
   - **Corrección:** dentro del `try` del caso 1, antes del GET, agregar `expect(Filament\Facades\Filament::getPanel('admin')->getBrandName())->toBe('Administración');`. Ajustar `CASOS` de la objeción 2.

4. **Tarea 5: «la reporta» es criterio de aceptación, pero ningún test de comportamiento lo comprueba.**
   - Solo lo cubre el texto literal `report($e);` en `BLOQUE`.
   - **Corrección:** en el caso 1, empezar con `Illuminate\Support\Facades\Exceptions::fake();` y terminar con `Illuminate\Support\Facades\Exceptions::assertReported(App\Exceptions\TenantNoConfigurado::class);`. Usar nombres completos, para no tocar los `use` del archivo, y ajustar `CASOS`.
   - Antes del arreglo, el rojo lo sigue dando el `assertOk()`, porque la excepción sin atrapar acaba en 500.

5. **Tarea 5, rojo del coordinador: la rama `rojo/muni-p0-perfil-institucion-r2-t5` queda para siempre en el repo compartido, sin dueño.**
   - **Corrección:** en «Fuera de alcance» o en el paso, decir quién la borra y cuándo; por ejemplo: «se borra al cerrar la PR, junto con el comentario en #192». Si no, declararla como deuda con dueño.

CRITICA: OBJECIONES
