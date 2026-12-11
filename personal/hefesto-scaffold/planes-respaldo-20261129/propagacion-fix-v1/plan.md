# Plan `propagacion-fix` — el push usa la cuenta de `--cuenta` y deshacer no deja restos

Repo: hefesto-scaffold (Hefesto). Worktree: `/home/cesar/ai-worktrees/hefesto-propagacion`, rama
`feature/propagacion` (carril `propagacion` ya aprobado; este plan corrige dos defectos encontrados después).
Spec de origen: `docs/superpowers/specs/2026-11-28-propagacion-design.md` (sección 6 «Modos» y «Seguridad»).

## Diagnóstico

Los dos defectos están verificados en el código y reproducidos con los tests adjuntos (en rojo hoy).

### Defecto 1 — el push no usa el token de `--cuenta`

- `generador/Propagacion/PublicadorGh.php:41`: se obtiene el token de la cuenta (`gh auth token --user <cuenta>`).
- `generador/Propagacion/PublicadorGh.php:43-44`: el `git push` se lanza con `Git::proceso(...)`, cuyo entorno
  es `Git::entorno()` sin extras (`generador/Propagacion/Git.php:65`). **El token no llega al push.** El push
  sale con la credencial que haya en la sesión: el ayudante de credenciales global, la cuenta activa de `gh`,
  la llave ssh del remoto o un `GH_TOKEN` heredado. Con `--cuenta` distinta de la activa, o falla con 404, o
  empuja con otra identidad.
- `generador/Propagacion/PublicadorGh.php:52-58`: sólo `gh pr create` recibe `GH_TOKEN`. El comentario de la
  clase (`:12-15`) promete algo que el push no cumple.
- Un remoto `origin` por ssh (`git@github.com:…`) ni siquiera consulta credenciales https: el token no sirve
  de nada si no se lleva el push a https. Un alias ssh (`git@github-otra:…`) fija la identidad por llave: no
  hay forma de garantizar la cuenta, así que se rechaza.
- Comprobado en este host (git 2.53.0), con `git credential fill` y `git remote get-url --push`:
  - `-c credential.helper=` vacía la lista de ayudantes heredada (global y del repo); el ayudante que se
    declara después es el único que responde.
  - Un ayudante bajo `credential.https://github.com.helper` no responde para otro servidor.
  - `-c url.https://github.com/.insteadOf=git@github.com:` (y `ssh://git@github.com/`) reescribe el `origin`
    ssh a https sólo en ese proceso; `git@github-otra:…` queda sin reescribir.
  - Con `GIT_ASKPASS` heredado (VS Code lo pone) un rechazo de credenciales deja a git esperando una ventana:
    hay que anularlo en el push.
- Test rojo hoy: `PublicadorEmpujaConLaCuentaTest` → 10 fallan de 11 (`PUSH_GH_TOKEN=` vacío en vez del token;
  los remotos ajenos no se rechazan).

### Defecto 2 — `git clean -fdq` sin `-x` deja restos al deshacer

- `generador/Propagacion/RepositorioGit.php:79-85`: `descartarCambios()` hace `reset --hard` y `clean -fdq`.
  Sin `-x`, `git clean` no ve lo que el `.gitignore` del proyecto ignora.
- `generador/Consola/ComandoUpgrade.php:292` y `:305-310`: `deshacer()` llama a `descartarCambios()` cuando
  algo falla después de crear la rama.
- Caso real: el scaffold nuevo trae un archivo en una ruta que el proyecto ignora (p. ej. `build/…`).
  `Propagador::escribir` lo crea (`generador/Propagacion/Propagador.php:299-314`), `git add -A -- <rutas>` lo
  rechaza («rutas ignoradas», `RepositorioGit.php:95`), se deshace… y el archivo queda en el árbol porque
  `clean -fd` no lo ve. El proyecto no queda «como estaba».
- **Decisión: NO se agrega `-x`.** `git clean -fdx` borraría todo lo ignorado del proyecto destino: `.env`,
  `vendor/`, `node_modules/`, `storage/`, bases sqlite. Es pérdida de datos y de secretos irrecuperable, y la
  spec prohíbe tocar `.env`. Lo seguro es borrar **sólo lo que la propagación creó**: las rutas con
  `Accion::Crear` del plan aplicado (por construcción no existían en el proyecto:
  `Propagador.php:122-126`), una por una, y sólo si no están versionadas, no salen del proyecto y no pasan
  por un enlace simbólico. `reset --hard` + `clean -fdq` se conservan tal cual para lo demás.
- Test rojo hoy: `DeshacerNoDejaRestosTest` → 3 fallan de 4 (queda `build/` y `cache/nuevo.txt`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos arreglos de causa en dos métodos existentes
  (pasar el token al proceso del push; borrar las rutas creadas al deshacer). No hay tres casos ni un
  acoplamiento nuevo que justifique un patrón: el parámetro `$origenPermitido` es un valor de configuración
  inyectado para poder probar sin red, no una Strategy.

## Contrato común

- `declare(strict_types=1)`, clases `final`, PHPStan nivel 8 sin `ignoreErrors` nuevos ni `@phpstan-ignore`.
  Mensajes al usuario en español. Ningún proceso por shell desde PHP: siempre `Process` con lista de
  argumentos.
- Todo git pasa por `Git::proceso` (neutraliza fsmonitor, hooks y firma). `push` conserva `--no-verify`.
- **Nunca** `gh auth switch`. El token **nunca** va en `argv`, ni en la URL del remoto, ni en `.git/config`,
  ni en un mensaje de error o log: sólo en el entorno del proceso que lo usa.
- Los tests de aceptación son **copia literal** de los adjuntos (`cmp` en la verificación final). No se
  editan. Si un test adjunto parece imposible de cumplir, se escribe `bloqueo.md`; no se cambia el test.
- No tocar la skill del arquitecto ni nada fuera de los archivos listados. No leer `.env`.
- Commits locales por tarea con
  `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, mensaje en español,
  sin atribución a IA. Nunca push ni PR.

## Tarea 1 — El push sale con el token de la cuenta

Archivos:

- `generador/Propagacion/PublicadorGh.php` (modificar).
- `tests/Generador/Propagacion/PublicadorEmpujaConLaCuentaTest.php` (nuevo: copia literal de
  `.superpowers/minimax/propagacion-fix/adjuntos/PublicadorEmpujaConLaCuentaTest.php.txt`).
- `tests/Generador/Propagacion/RegeneradorYPublicadorTest.php` (modificar sólo las tres construcciones, ver
  abajo).
- `docs/superpowers/specs/2026-11-28-propagacion-design.md` (sección 6, viñeta `--pr`) y `CHANGELOG.md`.

Contrato de `PublicadorGh`:

```php
/** El ayudante de credenciales del push: lee el token del entorno del proceso, nunca de argv. */
public const string AYUDANTE = '!f() { test "$1" = get && printf "username=x-access-token\npassword=%s\n" "$GH_TOKEN"; }; f';

public function __construct(
    private readonly string $gh = 'gh',
    private readonly string $git = 'git',
    string $origenPermitido = 'https://github.com/',
) {
    $this->origenPermitido = rtrim($origenPermitido, '/').'/';
}
```

(La constante va entre comillas simples: `\n` y `$GH_TOKEN` llegan literales al shell del ayudante. El valor
del token no aparece en ella.)

Configuración por proceso, la misma para comprobar el origen y para el push (después de
`Git::NEUTRALIZAR`, antes del subcomando):

```
-c url.https://github.com/.insteadOf=git@github.com:
-c url.https://github.com/.insteadOf=ssh://git@github.com/
-c credential.helper=
-c credential.<origenPermitido sin la barra final>.helper=<AYUDANTE>
```

Orden dentro de `publicar()`:

1. Validar cuenta y rama (como hoy, sin cambios).
2. **Comprobar el origen**: `git … remote get-url --push origin` con la configuración de arriba. Si falla o
   sale vacío → `ErrorDePropagacion` cuyo mensaje contiene la palabra `origin`. Si la URL efectiva no empieza
   por `$origenPermitido` (comparación con la barra final, así `https://github.com.malo.example/` no pasa) →
   `ErrorDePropagacion` cuyo mensaje contiene `origin`. En ambos casos **no** se pide el token ni se empuja.
3. Pedir el token (`gh auth token --user <cuenta>`, como hoy).
4. `git … push --no-verify origin refs/heads/<rama>:refs/heads/<rama>` con la configuración de arriba y el
   entorno `Git::entorno(['GH_TOKEN' => $token, 'GIT_ASKPASS' => 'false', 'SSH_ASKPASS' => 'false'])`.
   Sólo este proceso de git recibe el token; el del paso 2 no.
5. `gh pr create` como hoy. Los errores siguen pasando por `sinToken()`.

Edición de `RegeneradorYPublicadorTest.php` (su remoto es un repositorio local, que ahora hay que permitir
de forma explícita): las tres apariciones de `new PublicadorGh(($this->gh)())` y
`new PublicadorGh(($this->gh)(true))` pasan a `new PublicadorGh(($this->gh)(), 'git', $this->tmp.'/')` y
`new PublicadorGh(($this->gh)(true), 'git', $this->tmp.'/')`. Nada más cambia en ese archivo (el adjunto del
carril `propagacion` queda, a propósito, distinto en esas tres líneas).

Docs: en la spec, la viñeta `--pr` describe el push real (https con el token de la cuenta en el entorno del
proceso, origen de github.com obligatorio, alias ssh rechazado). En `CHANGELOG.md`, una entrada bajo la
sección sin publicar: «upgrade --pr: el push usa el token de la cuenta de --cuenta; rechaza un origin que no
sea de github.com».

Qué prueba el test adjunto (11 casos): el push recibe `GH_TOKEN` de la cuenta (y manda sobre un `GH_TOKEN`
de la sesión); `git credential fill` con la configuración recibida devuelve `x-access-token` y el token, no
la credencial ajena configurada en el proyecto, y no responde para otro servidor; origin https, ssh corto y
ssh largo de github.com terminan en `https://github.com/…`; `GIT_ASKPASS=false` en el push; el token no está
en ningún `argv` ni en el entorno de los otros git; `.git/config` queda byte a byte igual; alias ssh, dominio
parecido, otro servidor, ruta local y falta de origin se rechazan sin pedir token ni empujar; con
`$origenPermitido` local el push ocurre de verdad; si el push falla, el error dice `[token]` y no se abre PR.

Verificación (rojo antes del código, verde después):

```bash
bash $S/verificar.sh propagacion-fix 1 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/PublicadorEmpujaConLaCuentaTest.php'
bash $S/verificar.sh propagacion-fix 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/PublicadorEmpujaConLaCuentaTest.php tests/Generador/Propagacion/RegeneradorYPublicadorTest.php'
```

Salida esperada: en rojo, `Tests: 10 failed` (exit 1); en verde, exit 0 y ninguna prueba fallida (los avisos
`!` por la falta de `.env` del worktree son del entorno y ya existían).

Criterios de aceptación: los dos comandos como se indica; `grep -n "auth switch" generador/` sin
resultados fuera de comentarios; el token no se escribe en disco en ningún punto.

## Tarea 2 — Deshacer borra lo que la propagación creó, y nada más

Archivos:

- `generador/Propagacion/RepositorioGit.php` (modificar `descartarCambios`).
- `generador/Consola/ComandoUpgrade.php` (modificar `aplicar` y `deshacer`).
- `tests/Generador/Propagacion/DeshacerNoDejaRestosTest.php` (nuevo: copia literal de
  `.superpowers/minimax/propagacion-fix/adjuntos/DeshacerNoDejaRestosTest.php.txt`).
- `CHANGELOG.md`.

Contrato:

```php
/**
 * @param  list<string>  $creadas  rutas relativas que la propagación creó
 */
public function descartarCambios(array $creadas = []): void
```

- Primero `reset --hard -q HEAD` y `clean -fdq`, **sin `-x`**, como hoy.
- Después, por cada ruta de `$creadas`, se borra el archivo sólo si se cumplen **todas**:
  - es relativa, no vacía, sin segmentos `..`, `.` ni vacíos, y su primer segmento no es `.git`;
  - ningún directorio intermedio es un enlace simbólico (no se borra a través de un enlace);
  - existe como archivo regular o enlace;
  - **no está versionada** (`git --literal-pathspecs ls-files --error-unmatch -- <ruta>` sale 1; con
    cualquier otro código no se borra).
- Tras borrar, se quitan los directorios padre que hayan quedado **vacíos**, de adentro hacia afuera, sin
  llegar nunca a la raíz del proyecto y sin seguir enlaces. Un directorio con otros archivos se queda.
- Una ruta que no cumple se salta en silencio (es limpieza: no puede tapar el error original).
- `ComandoUpgrade::deshacer` recibe las rutas con `Accion::Crear` de `$cambios` y las pasa a
  `descartarCambios`. `aplicar` se las entrega. El comentario del método deja de prometer lo que no hacía.

Qué prueba el test adjunto (4 casos): se descarta lo versionado, lo nuevo y lo creado en rutas ignoradas
(incluido el directorio que quedó vacío) sin tocar `.env`, `vendor/` ni otros ignorados del proyecto; sin
rutas creadas el comportamiento es el de hoy; nunca se borra un versionado, ni fuera del proyecto, ni por un
enlace, ni dentro de `.git`; `upgrade --branch --pr` que falla en el commit termina con código 1, sin
publicar, en la rama original, sin la rama nueva y sin restos.

Verificación:

```bash
bash $S/verificar.sh propagacion-fix 2 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/DeshacerNoDejaRestosTest.php'
bash $S/verificar.sh propagacion-fix 2 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/DeshacerNoDejaRestosTest.php tests/Generador/Propagacion/ComandoUpgradePropagaTest.php tests/Generador/Propagacion/ComandoUpgradeEnlacesTest.php'
```

Salida esperada: en rojo, `Tests: 3 failed` (exit 1); en verde, exit 0 y ninguna prueba fallida.

Criterios de aceptación: los dos comandos como se indica; `grep -n "'clean'" generador/Propagacion` sigue
mostrando `-fdq` y ninguna variante con `x`.

## Verificación final

Todo lo pesado por `~/bin/carga-segura <nombre> -- <cmd>`, registrado con `verificar.sh … final`:

```bash
bash $S/verificar.sh propagacion-fix final 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion'
bash $S/verificar.sh propagacion-fix final './vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh propagacion-fix final './vendor/bin/pint --test generador/Propagacion generador/Consola/ComandoUpgrade.php tests/Generador/Propagacion'
bash $S/verificar.sh propagacion-fix final 'red-team-fuzzer .'
bash $S/verificar.sh propagacion-fix final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh propagacion-fix final 'cmp .superpowers/minimax/propagacion-fix/adjuntos/PublicadorEmpujaConLaCuentaTest.php.txt tests/Generador/Propagacion/PublicadorEmpujaConLaCuentaTest.php && cmp .superpowers/minimax/propagacion-fix/adjuntos/DeshacerNoDejaRestosTest.php.txt tests/Generador/Propagacion/DeshacerNoDejaRestosTest.php'
```

Salida esperada: todos con exit 0.

## Fuera de alcance

- Que `git add` rechace una ruta ignorada hace fallar toda la propagación (`RepositorioGit.php:95`): decidir
  si esas rutas deben informarse como `excluido` es una decisión de producto aparte. Acá sólo se garantiza
  que el fallo no deja restos.
- `gh pr create` con remotos por alias ssh, `http.extraheader` del repositorio, GitHub Enterprise.
- `ComandoAdd.php:141` (mensaje que sugiere `git clean -fd` a mano) y su git sin neutralizar.
- Filtros `clean/smudge` del proyecto (riesgo residual ya anotado en la spec).
- Cualquier push, PR o merge de esta rama.

PLAN_LISTO
