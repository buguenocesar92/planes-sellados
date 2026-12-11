# ARCOP — el 500 del alta por `comoSeBusca()`: estado de los repos que faltaban

**Fecha:** 2026-12-05
**Alcance:** los cinco repos de la lista del orquestador, más un barrido de toda la organización
municipal (`Graneros-Municipalidad`, 39 repos) para confirmar que no queda ninguno con el defecto.
**Restricciones respetadas:** sin push, sin PR, sin merge, sin despliegue. No se tocó ningún repo de
la lista salvo donde se dice lo contrario (que es: ninguno).

---

## 1. Resultado corto

**Ninguno de los cinco repos de la lista necesita el arreglo.** Los tres que son sistemas ya lo
tienen en `develop` y en `main`; los otros dos no son sistemas municipales (uno es el worktree de
un repo ya arreglado y el otro es el worktree de otro repo ya arreglado). El barrido de la
organización confirma que **los seis sistemas municipales que montan el panel ARCOP declaran
`comoSeBusca()`**: nadie tiene el 500.

**No se creó ningún worktree ni se commiteó nada**, porque no hay un solo repo al que aplicarle
el método. La TDD (test rojo con el error exacto del 500) no se ejecutó por la misma razón: no
había defecto que reproducir.

Lo que sí quedó hecho, y es lo que pedía el encargo:

1. Verificación del estado real de cada repo (no del checkout local, que en varios casos está
   atrasado o pisado por otra rama).
2. El **texto de `comoSeBusca()` que le corresponde a cada sistema**, comprobado contra cómo
   busca ese repo de verdad.
3. El **orden con `laravel-muni-shared` 1.27.x**, dicho repo por repo.
4. La **nota de compatibilidad propuesta para el README de `muni-ui`** (redactada, **no aplicada**).

---

## 2. La tabla

| repo | qué es realmente | estado | qué falta | qué hice | rama y sha de referencia |
|---|---|---|---|---|---|
| `~/Dev/muni/inventario-graneros` | sistema municipal con panel ARCOP | **ya arreglado** | nada | verificado, sin cambios | `origin/develop` `6d952e0` (método en `710038e`, interfaz en `e5ac221`); `origin/main` `12c0217` |
| `~/Dev/muni/scaffold-laravel-filament-pwa` | scaffold municipal | **ya arreglado (tronco)** | nada | verificado, sin cambios | `origin/develop` `ac529fc`; método en `1919c5e`, interfaz en `19861fc`, test del generador en `c7cf571` |
| `~/Dev/muni/ferias-api-despliegue-20261026` | **worktree** de `ferias-api-graneros` en la rama vieja `hotfix/codex-ghcr-ferias-isla` | **no aplica** | nada en el repo: ya está arreglado y mergeado (PR #139) | verificado, sin cambios | worktree en `b9d5e3f`; el repo en `graneros/develop` `0718b6c` (PR #139, mergeado 2026-12-05 12:53) |
| `~/Dev/muni/laravel-muni-ui` | el paquete, no un sistema | **no tocar** (según el encargo) | solo la nota de compatibilidad del README, que **no** se aplicó | redacté la nota (sección 6) | `origin/develop` `e688f8b`; publicada `v0.24.0` |
| `~/Dev/muni/seguridad-graneros-mfa` | **worktree** de `seguridad-graneros` en la rama vieja `bugfix/minimax-cve-2026-10-27` | **no tocar** | nada: el repo ya lo tiene | verificado, sin cambios | worktree en `0b6e25ab`; el repo en `origin/develop` `6faed614` |

### Corrección sobre las premisas de la lista

Dos entradas de la lista no eran lo que parecían:

- **`ferias-api-despliegue-20261026` no es un repo municipal**: su `.git` es un archivo de 95 bytes
  que apunta a `/home/cesar/Dev/muni/ferias-api-graneros/.git/worktrees/ferias-api-despliegue-20261026`,
  y sus dos remotes (`origin` y `graneros`) apuntan al mismo repo que `~/Dev/muni/ferias-api-graneros`.
  Es un **checkout pineado a octubre de una rama vieja**, no un sistema. El repo ya tiene el fix.
- **`seguridad-graneros-mfa` tampoco es un clon aparte**: su `.git` apunta a
  `/home/cesar/Dev/muni/seguridad-graneros/.git/worktrees/seguridad-graneros-mfa`. Es un worktree
  de `seguridad-graneros` en una rama de octubre.

### El caso de `inventario-graneros` (por qué el orquestador lo vio pendiente)

El checkout local está en `main` con **un solo commit** (`b84da62 chore: proyecto Inventario Graneros
generado desde el scaffold`), sin el método. Ahí se ve el defecto. Pero:

- `origin/develop` (`6d952e0`) **sí** lo tiene.
- `origin/main` (`12c0217`) **sí** lo tiene.
- `main` local **no** es ancestro de `develop`: el checkout local está en una historia distinta.

Conclusión: el checkout local es el que está atrasado, no el repo. Igual la instrucción de leer
con `git show origin/develop:<ruta>` era la correcta; además hice el fetch, porque
`origin/develop` local de varios repos estaba viejo (en `ferias-api-graneros`, `origin` es HTTPS y
la cuenta personal no lo ve: `git fetch origin` falla con *Repository not found*; hay que usar el
remote `graneros`).

---

## 3. El texto de `comoSeBusca()` de cada sistema

Cada texto está comprobado contra el `buscar()` real de su repo. **Ninguno es copia del de
`seguridad-graneros`**: allá los nombres van cifrados y el RUT es lo único buscable; en los otros
los nombres van en claro y se busca por nombre o apellido.

| repo | texto de `comoSeBusca()` | cómo busca de verdad | ¿coincide? |
|---|---|---|---|
| `dispositivos-graneros` | `Busca por número de documento —con o sin puntos ni guiones— o por nombre o apellido. El documento es lo único que identifica sin ambigüedad: dos vecinos pueden llamarse igual.` | `porDocumento($termino) OR nombres like %t% OR apellidos like %t%` | sí |
| `ferias-api-graneros` | *el mismo texto que dispositivos* | idéntico | sí |
| `inventario-graneros` | `Busca por número de documento (con o sin puntos ni guión), por nombres o por apellidos.` | `porDocumento($termino) OR nombres like %t% OR apellidos like %t%` (documento enmascarado en pantalla) | sí |
| `scaffold-laravel-filament-pwa` (tronco) | `Busca por número de documento (con o sin puntos y guion), nombres o apellidos.` | igual que inventario | sí |
| `discapacidad-graneros` | `Busca por RUT, nombre o apellido en el registro comunal.` | `nro_documento_norm like t% OR nombres like %t% OR apellidos like %t%` | sí |
| `seguridad-graneros` | `Busca por RUT (con o sin puntos y guión). El nombre y el apellido van cifrados en la base y no se pueden buscar por texto: si no tienes el RUT a mano, ubica el incidente por folio en el listado y entra al RUT del denunciante desde ahí.` | **solo** `nro_documento_norm like t%` | sí (y es el único con nombres cifrados) |

---

## 4. Orden con `laravel-muni-shared` 1.27.x (repo por repo)

**Qué es el riesgo.** `laravel-muni-shared` 1.27.3 agrega `DetectorDeRun`: antes de escribir en la
bitácora (que es *append-only* y se conserva años) rechaza el evento si los datos traen un RUN.
`BitacoraEnBaseDeDatos::registrar()` lanza `Muni\Shared\Privacidad\RunEnLaBitacora`. No es un dato
que se pueda corregir después, así que el paquete obliga a registrar **el hecho, no el número**.

**Dónde muerde.** En el formulario de acreditación de edad: `App\Filament\Pages\AcreditarEdadArcop`
registraba `'documento' => $datos['documento_acreditacion']` (la cédula que el funcionario escribe).
Un RUN como `12.345.678-5` o `12345678-5` casa con el patrón y la acreditación moría con
`RunEnLaBitacora` — un 500 en el formulario.

**Quién tiene ese formulario.** Solo dos sistemas en toda la organización (code search de
`edad_acreditada`): `seguridad-graneros` y `atencionvecino`. El scaffold **no lo genera** (no existe
ningún archivo con `Acreditar`/`edad` en su árbol), y ningún otro repo de la organización lo tiene.
El propio alta ARCOP tampoco se ve afectada: `Solicitudes::registrar()` (que es lo que escribe el
paquete `muni-ui` desde `CreateSolicitud`) escribe en la bitácora `solicitud_id` y `tipo`, nunca el
documento.

| repo | shared en el lock | ¿sube a 1.27.x? | ¿tiene el formulario de acreditación de edad? | ¿está arreglado? | Veredicto |
|---|---|---|---|---|---|
| `seguridad-graneros` | v1.27.3 | ya está | **sí** (`app/Filament/Pages/AcreditarEdadArcop.php`) | **sí** (PR #426, mergeado en `develop` el 2026-12-05, `41a71df2`) | **puede seguir** |
| `atencionvecino` | v1.27.3 | ya está | **sí** (`app/Http/Controllers/Privacidad/AcreditarEdadController.php`) | **sí** (registra `tipo_documento` con el enum `TipoDeDocumentoDeAcreditacion`) | **puede seguir** |
| `scaffold-laravel-filament-pwa` | v1.27.0 (constraint `^1.27`) | **sí**, PR #220 abierto (`9ce83ae`) | no (no lo genera) | no aplica | **puede subir** |
| `inventario-graneros` | v1.27.3 | ya está | no | no aplica | **puede seguir** |
| `discapacidad-graneros` | v1.27.3 | ya está | no | no aplica | **puede seguir** |
| `dispositivos-graneros` | v1.27.3 | ya está | no | no aplica | **puede seguir** |
| `ferias-api-graneros` | v1.27.3 | ya está | no | no aplica | **puede seguir** |
| `rrhh-graneros` | v1.27.1 | sí, si sube | no | no aplica (no escribe en la bitácora de privacidad) | **puede seguir** |
| `licencias-graneros` | v1.27.3 | ya está | no | no aplica (su `SolicitudResource` es propio y no usa `RegistroDeEvidencia`) | **puede seguir** |

**La regla general, para cualquier repo que suba `shared` a 1.27.x.** El lanzón lo produce
`RegistroDeEvidencia::registrar()` (la bitácora de privacidad), no el resto: cualquier escritura
propia que mande un RUN a esa bitácora muere con `RunEnLaBitacora`. Se revisaron los repos con
`shared` 1.27.x y con panel de privacidad propio (`licencias-graneros`, `rrhh-graneros`): sus
`->registrar()` son de otros dominios (exámenes, solicitudes de personal) y no llegan a
`RegistroDeEvidencia`. El comando `privacidad:comprobar-evidencia-cedula` de `seguridad-graneros`
ya existe para auditar y limpiar las filas históricas que tengan una cédula.

**Cómo quedó arreglado `seguridad-graneros`.** El campo de texto libre «Cédula de identidad N.º …»
se reemplazó por un `Select` con el **tipo** de documento (`tipo_documento_acreditacion`, enum:
`cedula_identidad`, …) y a la bitácora va `['tipo_documento' => ..., 'corrige_una_acreditada' => ...]`.
El test `tests/Feature/AcreditarEdadArcopTest.php` comprueba que
`DetectorDeRun::contiene($entrada->datos)` sea `false` y que el RUN de la persona no aparezca en la
entrada.

**Cómo quedó arreglado `atencionvecino`.** Igual de simple: el campo `documento` (texto libre) pasó
a `tipo_documento`, validado contra el enum `TipoDeDocumentoDeAcreditacion`, y a la bitácora va
`['tipo_documento' => $tipo->value]`. El test es `tests/Feature/Privacidad/AcreditarEdadTest.php`.

**Aviso sobre el PR #220 del scaffold.** Sube `shared` a 1.27.3 (`9ce83ae`: solo `composer.json` y
`composer.lock`) **sin entrada en el CHANGELOG** que explique el cambio de comportamiento de la
bitácora. No arrastra el riesgo del `RunEnLaBitacora` (el scaffold no genera ese formulario ni
escribe en la bitácora con documentos), pero un sistema generado desde ahí hereda el comportamiento
nuevo sin saberlo. Conviene una línea en el CHANGELOG del scaffold antes de mergearlo.

---

## 5. El barrido completo (para que nadie tenga que repetirlo)

Los seis sistemas de la organización que montan el plugin ARCOP de `muni-ui`
(`PanelArcopPlugin`, encontrado con `gh api search/code`) y su estado:

| repo | `comoSeBusca()` | implementa `DescribeComoSeBusca` | `muni-ui` en el lock | ¿la llamada es ciega? | ¿500 sin el método? |
|---|---|---|---|---|---|
| `dispositivos-graneros` | sí | sí | v0.19.0 | sí | **sí** |
| `ferias-api-graneros` | sí | sí | v0.19.0 | sí | **sí** |
| `seguridad-graneros` | sí | **no** | v0.23.0 | sí | **sí** |
| `discapacidad-graneros` | sí | sí | v0.22.2 | sí | **sí** |
| `inventario-graneros` | sí | sí | v0.23.1 | no | no |
| `scaffold-laravel-filament-pwa` | sí | sí | v0.23.1 | no | no |

**Cómo se protege el paquete, por versión** (`muni-ui` `src/Filament/Privacidad/SolicitudResource.php`):

| `muni-ui` | cómo lee el texto | sin `comoSeBusca()` |
|---|---|---|
| 0.19.0 – 0.23.0 | `->helperText(self::plugin()->buscador()->comoSeBusca())` a ciegas | **500** |
| 0.23.1 – 0.24.x | `instanceof DescribeComoSeBusca`, y si no, `method_exists()` + `ReflectionMethod::isPublic()` | texto por defecto (sin 500) |
| 0.25.0 (futuro) | solo `instanceof DescribeComoSeBusca` | texto por defecto, en silencio |

Los repos que quedaron en versiones ciegas (0.19.0, 0.22.2, 0.23.0) **dependen** del método
público: si alguien lo saca, el 500 vuelve. Por eso el método va como `public function` y **no**
como `implements DescribeComoSeBusca` a secas (la interfaz no existe antes de `shared` 1.27 y
declararla sin la clase sería fatal al cargar el archivo).

---

## 6. Nota de compatibilidad propuesta para el README de `muni-ui` (**no aplicada**)

Hoy el README de `muni-ui` v0.24.0, en «Lo que el sistema adoptante tiene que poner de su lado»,
punto 3, dice:

> 3. Un buscador que implemente `Muni\Shared\Privacidad\Contratos\BuscaTitulares` (el alias
>    `Muni\Ui\Filament\Privacidad\Contratos\BuscaTitulares` está deprecado). Opcional: si además
>    implementa `Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca` (existe desde
>    laravel-muni-shared 1.27; este paquete no obliga a subirla), su `comoSeBusca()` es la ayuda
>    bajo el selector de titular, como texto plano; si no la implementa, o devuelve un texto
>    vacío, el panel muestra un texto por defecto. (Hasta 0.25.0, un `comoSeBusca()` público sin la
>    interfaz también se respeta, como transición.)

Lo que falta es decir **qué tiene que hacer el adoptante**, no solo qué puede hacer. Texto
propuesto (a insertar en ese mismo punto 3, o como nota aparte):

> **Compatibilidad (0.23.1 → 0.24.0).** El panel dejó de dar 500 cuando el buscador no declara
> `comoSeBusca()`: ahora muestra su texto por defecto. Eso **no** significa que el método sea
> opcional para tu sistema. El texto por defecto del panel describe una búsqueda que no es la
> tuya, y quien atiende en el mesón necesita saber con qué datos se busca a la persona que tiene
> enfrente. Declara `comoSeBusca()` en tu `BuscadorDePersonas` y devuelve el texto de **tu**
> búsqueda: por qué datos se busca y cuál de ellos identifica sin ambigüedad.
>
> **Qué pasa en 0.25.0.** A partir de esa versión el panel respeta únicamente el contrato
> `Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca` (existe desde `laravel-muni-shared` 1.27;
> este paquete no obliga a subir la shared). Un `comoSeBusca()` público **sin** la interfaz deja de
> mostrarse y el panel vuelve al texto por defecto, **sin avisar**. Agrega
> `implements DescribeComoSeBusca` a tu buscador antes de subir a 0.25.0; el texto no cambia al
> hacerlo.
>
> **Con versiones anteriores del panel.** Con `laravel-muni-ui` 0.19 a 0.23.0 el panel llama a
> `comoSeBusca()` sin preguntar, así que el método no es opcional: sin él, abrir el alta de
> solicitudes ARCOP responde **500**.

Alternativa equivalente, si el orquestador prefiere que la nota vaya al CHANGELOG en vez del
README (sección «Obsoleto» de la 0.25.0):

> - **`comoSeBusca()` sin `implements DescribeComoSeBusca` deja de respetarse.** El panel ya no da
>   500 desde 0.23.1, pero desde 0.25.0 el texto por defecto es lo único que se muestra si el
>   buscador no implementa la interfaz. Quien tenga el método público sin la interfaz debe
>   agregar `implements DescribeComoSeBusca` antes de subir.

**No se aplicó ninguno de los dos**: `laravel-muni-ui` no es un sistema municipal y el cambio es
documentación del paquete, que corresponde al orquestador.

---

## 7. Hallazgos que quedan abiertos (no tocados, con el motivo)

### 7.1 `seguridad-graneros` declara `comoSeBusca()` pero **no** implementa `DescribeComoSeBusca`

Es el único de los seis en ese estado. Hoy no muerde: su constraint es `muni-ui ^0.23`, que en
versionado 0.x no cruza el minor, así que no puede instalar 0.24 ni 0.25. Pero si sube el
constraint, el texto propio **se pierde en silencio** (el panel cae al texto por defecto y no
avisa). El arreglo es de dos líneas, y `shared` v1.27.3 ya está instalado, así que la interfaz
existe hoy:

```php
use Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca;

class BuscadorDePersonas implements BuscaTitulares, DescribeComoSeBusca
```

No lo apliqué: `seguridad-graneros` está en pausa por decisión de César (régimen del 2026-12-02) y
tiene un worktree MFA en curso; tocarlo ahí es pedir una colisión con otra sesión.

### 7.2 `dispositivos-graneros` y `ferias-api-graneros` quedan atrapados en la versión ciega

`dispositivos-graneros` tiene PR #135 abierto (`^0.19` → `^0.22`, v0.22.2). Con 0.22.x la llamada
sigue siendo ciega: el método público no es opcional, es **necesario**. Recomendación: subir a
`^0.23.1` como mínimo, que es donde el panel deja de llamar a ciegas y empieza a tolerar un
buscador sin el método. Lo mismo para `ferias-api-graneros` (`^0.19`, v0.19.0 instalado).

### 7.3 El worktree `ferias-api-despliegue-20261026` está en una rama sin el método

Está en `hotfix/codex-ghcr-ferias-isla` (`b9d5e3f`, octubre) y su `BuscadorDePersonas` **no**
declara `comoSeBusca()`; `origin/develop` ya no contiene esa rama. Como el directorio trae
`docker-compose.prod.yml` y `README-despliegue.md`, es un entorno de despliegue: **desplegar desde
ahí** llevaría un sistema sin el método (500 en el alta ARCOP). Recomendación: no desplegar desde
ese worktree, o actualizar su rama a `develop` antes.

### 7.4 PR #220 del scaffold sin entrada en el CHANGELOG

Ver sección 4.

---

## 8. Cómo se verificó (para repetirlo)

```bash
# 1. El archivo en la rama real (no el checkout local)
git -C <repo> fetch <remote> --prune
git -C <repo> show origin/develop:app/Privacidad/BuscadorDePersonas.php

# 2. Quién monta el panel ARCOP, en toda la organización
GH_TOKEN="$(gh auth token --user muni-graneros)" \
  gh api -X GET search/code -f q='PanelArcopPlugin org:Graneros-Municipalidad' \
  --jq '.items[] | .repository.name + " :: " + .path'

# 3. Versión del paquete que llama a ciegas
git -C laravel-muni-ui show v0.23.0:src/Filament/Privacidad/SolicitudResource.php | grep -n comoSeBusca
git -C laravel-muni-ui show v0.23.1:src/Filament/Privacidad/SolicitudResource.php | grep -n comoSeBusca
```

**Trampas del entorno (mismo para quien siga):**

- La organización en GitHub es **`Graneros-Municipalidad`**, no `muni-graneros`: `gh repo list
  muni-graneros` devuelve un solo repo (el de la propia org) y el barrido en GitHub sale vacío.
- `gh pr view -R muni-graneros/<repo>` **sí** funciona (GitHub redirige el nombre viejo), pero
  `gh api repos/muni-graneros/...` **no**.
- `git fetch origin` falla en varios repos (el `origin` es HTTPS y la cuenta personal no los ve):
  hay que usar el remote `graneros` (SSH) o `GH_TOKEN` de `muni-graneros`.
- **Un remote distinto puede tener una ref `develop` vieja sin que nadie lo note.** En
  `inventario-graneros` el remote `graneros` tenía `graneros/develop` en `445b4ab` mientras el
  `develop` real en GitHub estaba en `6d952e0`: el `git fetch origin` (que sí funcionó) es el que
  actualiza la ref correcta. Para el sha de verdad, `git ls-remote <remote> develop`; para el
  contenido, `git show origin/develop:<ruta>` con el remote que se haya fetcheado.
- `git grep` está bloqueado por el hook `rtk` en este entorno; `git show <ref>:<ruta>` sí pasa.
- Al leer un archivo por la API de GitHub, un 404 devuelve `{"message":"Not Found"}` y
  `jq -r '.content'` devuelve la **cadena** `"null"`, que `base64 -d` decodifica a tres bytes de
  basura: eso da falsos positivos de "el archivo existe". Hay que pedir
  `jq -r 'if .content then .content else empty end'`.
- Los worktrees tienen `.git` como **archivo** (no directorio): `[ -d .git ]` los descarta de un
  barrido de repos.
