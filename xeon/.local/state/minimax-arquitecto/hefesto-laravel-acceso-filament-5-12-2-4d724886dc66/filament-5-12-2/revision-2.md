La ronda 2 queda aprobada. El cambio cumple los criterios del plan, y el arreglo hecho fuera de `composer.json` y `CHANGELOG.md` está justificado.

**Lo que contrasté contra el diff y el código:**

- **`composer.json:16`** quedó en `"filament/filament": "^5.12.2"`, sin bloque `conflict`. No cambió ninguna otra restricción.
- **`CHANGELOG.md`**: la entrada nueva es el primer ítem de `### Seguridad` y menciona los 18 avisos y los cuatro tipos que pide el plan. También explica el arreglo de código, como exige el plan cuando la suite falla con la versión nueva.
- **`src/Candados/CandadosDeAcceso.php:730,744`**: lo comparé con el código de Livewire en `vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php`. En la línea 195, Livewire responde 404 si `memo.route` no coincide con la ruta que resuelve `path`. En las líneas 215-222 arma esa ruta como `['uri' => $route->uri(), 'domain' => $route->getDomain()]`. El helper ahora la arma igual, desde la misma ruta que resuelve `$path`, así que replica lo que llevaría un navegador legítimo.
  - El arreglo no debilita los tests. El middleware se sigue aplicando, y el caso sin segundo factor todavía exige que se redirija a `mfa.verify`.
  - No toca código de producción: `actualizacionLivewireDesde` solo arma peticiones de prueba.
- **Verificaciones** (en `verificacion.txt`):
  - `jq` sobre `composer.json`: exit 0.
  - `composer update "filament/*" -W`: la primera vez salió con 3 porque no había `composer.lock`. MiniMax corrió entonces un `composer update -W` completo y repitió el comando del plan, que salió con 0. El lock no quedó versionado, como pide el plan.
  - `composer show filament/filament`: `v5.12.2`. Livewire quedó en `v4.4.10`.
  - Pest: la primera corrida dio 3 fallos por el 404; tras el arreglo, 130 pasan.
  - PHPStan y Pint: exit 0.
  - `composer audit` sin avisos de `filament/*`.
  - Escáneres: 0 hallazgos altos. El único MEDIO de `red-team-fuzzer` es una contraseña de prueba de un usuario ficticio (`ana@example.com`), no un secreto real.
- **Commit `630f89c`**: incluye solo esos 3 archivos, en español y sin atribución a ninguna IA.
- **Seguridad**: no hay inyección, IDOR, SSRF ni secretos en el código. No hay nada fuera de alcance: no se subieron otras dependencias ni se tocó el PR #10.

Un detalle menor que no bloquea: el CHANGELOG atribuye a "Filament 5.12" la validación del origen. Esa comprobación la hace Livewire 4.4.10 (`PersistentMiddleware.php:115`), así que convendría corregir la frase en algún momento.

VEREDICTO: APROBADO
