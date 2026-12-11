# E — Contrato público observable de `hefesto/laravel-arcop-panel`

Fase de sala limpia. Fuentes leídas (ref `origin/develop`): `README.md`, `CHANGELOG.md`,
`composer.json`, `config/arcop-panel.php`, `routes/arcop.php`, `src/Permisos.php`, la única
migración de `database/migrations/` y todos los archivos de `tests/`. No se abrió
`src/Http`, `src/Vista`, `src/Bitacora`, `src/Recepcion`, `resources/`, el service provider
ni `AdoptanteIncompleto.php`. Los nombres de clase internos que aparecen abajo salen de un
`use` en un test o de una mención en el README; se marcan como **internos** cuando no
forman parte del contrato.

Convención: "[T]" = asertado por un test; "[R]" = solo lo afirma el README o la config, no
hay test que lo compruebe; "[?]" = duda abierta.

---

## 1. Propósito y requisitos del adoptante

### Propósito
Panel web server-rendered (Blade puro, sin Filament, Livewire, Tailwind ni JavaScript, sin
`package.json`) que da a los **operadores internos ARCOP** de una organización (funcionarios
de mesón y quienes resuelven) la superficie para el ciclo de solicitudes de derechos de la
**Ley 21.719**: recibir la solicitud de un titular (acceso, rectificación, supresión,
portabilidad, etc.), tomar el caso, resolverlo con fundamento, aplicar rectificación o
supresión, y entregar la copia del expediente. No es una pantalla para el ciudadano: el
titular nunca entra al panel; lo atiende un funcionario autenticado del sistema adoptante.

Las reglas legales del ciclo (plazos, qué tipo da derecho a qué, cuándo se puede suprimir)
**no** viven en el panel sino en `hefesto/laravel-shared` (`Hefesto\Shared\Privacidad\…`).
El panel es la superficie HTTP sobre ese núcleo. Tampoco decide qué deja de hacer el
sistema adoptante ante un bloqueo (eso lo declara el adoptante en `alcance_del_cese`).

### Plataforma [T/R]
- PHP `^8.3`; `illuminate/http|routing|support|view` `^12.0|^13.0`; `hefesto/laravel-shared` `^0.1`.
- `require` de producción exactamente: `php`, `hefesto/laravel-shared`, `illuminate/http`,
  `illuminate/routing`, `illuminate/support`, `illuminate/view` (en ese orden) [T]. Sin
  `package.json` en la raíz [T].
- Service provider autodescubierto vía `extra.laravel.providers` [R].
- Paquete privado, licencia `proprietary`; se instala por VCS privado con tags [R].

### Lo que el adoptante DEBE proveer
1. **Modelo titular**: su modelo Eloquent de personas implementa
   `Hefesto\Shared\Privacidad\Contratos\TitularDeDatos`. Métodos que usa el fixture (y por lo
   tanto el contrato del núcleo): `titularNombre(): string`, `titularDocumento(): string`,
   `exportarDatosPersonales(): array`, `purgarDatosSensibles(): void`, `anonimizar(): void`,
   `camposRectificables(): array<int,string>`, `fechaNacimientoTitular(): ?DateTimeInterface`.
2. **Binding `BuscaTitulares`** (`Hefesto\Shared\Privacidad\Contratos\BuscaTitulares`):
   `buscar(string $termino): array<clave => etiqueta>` y
   `encontrar(int|string $clave): (Model&TitularDeDatos)|null`.
3. **Binding `VerificadorIdentidad`** (`…\Contratos\VerificadorIdentidad`):
   `verificar(array $contexto): ResultadoVerificacion`; el contexto trae al menos `titular`,
   `credencial` y `funcionario_id`.
4. **Binding `PropagaSupresion`** (`…\Contratos\PropagaSupresion`): el TestCase enlaza
   `SupresionSoloLocal`; sin declararlo, "el módulo se niega a suprimir" (comentario del test,
   comportamiento del núcleo shared) [T indirecto].
5. **Los tres permisos** mapeados con `Gate::define(Permisos::VER|RECIBIR|RESOLVER, …)`. El
   paquete los registra **denegando** si el adoptante no los definió, y nunca pisa uno ya
   definido (orden indiferente) [T].
6. **Autenticación propia**: el panel no trae login. La pila por defecto es `web` + `auth`;
   el adoptante debe tener una ruta nombrada `login` (a ella redirige un anónimo) [T]. El
   modelo de usuario es el `Authenticatable` del adoptante (`auth.providers.users.model`);
   su id queda como funcionario que registra / resuelve.
7. **Config del módulo de privacidad (shared)**:
   - `privacidad.sistema` (`PRIVACIDAD_SISTEMA`): identificador del sistema; el panel filtra
     todo por él. Sin valor la bandeja sale vacía [R]; solicitudes de otro sistema dan 404 [T].
   - `privacidad.disco_evidencia` (`PRIVACIDAD_DISCO_EVIDENCIA`): disco donde se guarda el
     documento de acreditación. Si es `null` y se sube un documento, la recepción lanza
     `AdoptanteIncompleto` con un mensaje que menciona "disco" y no crea la solicitud [T].
   - `privacidad.plazo_respuesta_dias` (los tests usan 30): define `vence_en` [T].
8. **Finalidades** (`Hefesto\Shared\Privacidad\Modelos\Finalidad`) registradas para el
   sistema (los tests crean una con `BaseLicitud::FuncionLegal`) [T indirecto].
9. **Publicar el CSS** (`vendor:publish --tag=arcop-panel-css` → `public/vendor/arcop-panel/arcop-panel.css`),
   idealmente en `post-update-cmd` con `--force` [R; la publicación se aserta T].
10. **Migraciones**: las tablas las trae `laravel-shared`. El panel solo aporta una migración
    publicable opcional (ver §3 bis).

### Errores de adopción incompleta [T]
Si falta un binding, el contenedor no debe explotar con `Target [...] is not instantiable`,
sino con una excepción `Hefesto\Arcop\AdoptanteIncompleto` (nombre público, contrato) con
fábricas `faltaElBuscador()` (mensaje contiene "no declaró cómo busca a los titulares") y
`faltaElVerificador()` (mensaje contiene "identidad acreditada en su mesón"). Una tercera
situación (sin disco de evidencia) lanza la misma clase con mensaje que contiene "disco".

### Tags publicables [T/R]
`arcop-panel-config` → `config/arcop-panel.php` [T]; `arcop-panel-views` →
`resources/views/vendor/arcop-panel/` [T]; `arcop-panel-css` →
`public/vendor/arcop-panel/arcop-panel.css` [T]; `arcop-panel-migrations` [R]. Namespace de
vistas `arcop-panel::` (layout por defecto `arcop-panel::layouts.app`) [R].

---

## 2. Rutas

Todas bajo el prefijo `arcop-panel.prefijo` (defecto `privacidad`), con la pila
`arcop-panel.middleware` (defecto `['web','auth']`), nombres con prefijo `arcop.`.
Parámetro de solicitud: `{solicitudArcop}` (no `{solicitud}`), resuelto por un binding
explícito que filtra por `privacidad.sistema`. Permiso por middleware `can:<permiso>`.

Comunes a todas [T]: anónimo → 302 a `route('login')`; autenticado sin el permiso exigido → 403
(aunque tenga los otros dos); con solo el permiso exigido → nunca 403.
Rutas con `{solicitudArcop}`: id de otro sistema → 404 en todas las formas (GET y POST).

| # | Método | URI (tras prefijo) | Nombre | Middleware extra | Permiso | Qué hace | Respuestas según tests |
|---|---|---|---|---|---|---|---|
| 1 | GET | `solicitudes` | `arcop.solicitudes.index` | — | `arcop.ver` | Bandeja paginada de solicitudes del sistema | 200; paginación propia; sin filas de otro sistema |
| 2 | GET | `solicitudes/recibir` | `arcop.solicitudes.buscar` | — | `arcop.recibir` | Paso 1: formulario de búsqueda y, si hay búsqueda en sesión, la lista de resultados | 200; `?q=` en query se ignora (no busca ni registra) |
| 3 | POST | `solicitudes/recibir` | `arcop.solicitudes.buscar.ejecutar` | `throttle:{buscador.throttle}` | `arcop.recibir` | Ejecuta la búsqueda (campo `q`), guarda resultado en sesión, registra en bitácora | 302 a `/privacidad/solicitudes/recibir` (sin query string); 429 al intento 21 en la ventana |
| 4 | GET | `solicitudes/recibir/{referencia}` (`[0-9a-f]{32}`) | `arcop.solicitudes.formulario` | `throttle:{buscador.throttle},arcop-titular` (cubeta separada) | `arcop.recibir` | Paso 2: formulario de recepción para el titular referenciado; registra la consulta en bitácora | 200 con referencia válida de esta sesión; 404 si inventada, de otra sesión, ya consumida, si el titular desapareció o si se usa la clave real del titular (no calza el patrón); 429 al intento 21 |
| 5 | POST | `solicitudes` | `arcop.solicitudes.store` | — | `arcop.recibir` | Paso 3: registra la solicitud | 302 al éxito; errores de sesión en `titular`, `tipo`, `solicitante`, `detalle`, `acreditacion`, `modulo` |
| 6 | GET | `solicitudes/{solicitudArcop}` | `arcop.solicitudes.show` | — | `arcop.ver` | Ficha/expediente en pantalla: datos, línea de tiempo legible, acciones disponibles | 200; 404 si es de otro sistema |
| 7 | GET | `solicitudes/{solicitudArcop}/expediente` | `arcop.solicitudes.expediente` | — | `arcop.resolver` | Descarga JSON del expediente del titular | 200 `application/json; charset=utf-8`, `Cache-Control` con `no-store`; 403 si el tipo no da derecho a copia o si la solicitud fue rechazada; distinto de 200 si no se puede serializar; 404 otro sistema |
| 8 | POST | `solicitudes/{solicitudArcop}/tomar` | `arcop.solicitudes.tomar` | — | `arcop.resolver` | El funcionario toma el caso | 302; GET → 405; 404 otro sistema |
| 9 | GET | `solicitudes/{solicitudArcop}/resolver` | `arcop.solicitudes.resolver` | — | `arcop.resolver` | Página del formulario de resolución (no cambia estado) | 200; 404 otro sistema |
| 10 | POST | `solicitudes/{solicitudArcop}/resolver` | `arcop.solicitudes.resolver.aplicar` | — | `arcop.resolver` | Resuelve con `resultado` + `fundamento` | 302; error en `resultado` si se intenta acoger a mano una rectificación; 404 otro sistema |
| 11 | GET | `solicitudes/{solicitudArcop}/rectificar` | `arcop.solicitudes.rectificar` | — | `arcop.resolver` | Página de rectificación | no 403 con el permiso [T]; resto [?] |
| 12 | POST | `solicitudes/{solicitudArcop}/rectificar` | `arcop.solicitudes.rectificar.aplicar` | — | `arcop.resolver` | Aplica `valores[campo]` + `fundamento`, acoge | 302; error en `valores` si nada cambia |
| 13 | GET | `solicitudes/{solicitudArcop}/suprimir` | `arcop.solicitudes.suprimir` | — | `arcop.resolver` | Página de supresión con el alcance del derecho, sin efectos | 200; 404 otro sistema |
| 14 | POST | `solicitudes/{solicitudArcop}/suprimir` | `arcop.solicitudes.suprimir.aplicar` | — | `arcop.resolver` | Suprime (anonimiza al titular) con `fundamento`, acoge | 302; 404 otro sistema |

Total: **14 rutas** (9 GET, 5 POST).

Orden de registro relevante: `solicitudes/recibir` va antes de `solicitudes/{solicitudArcop}`
para que "recibir" no se interprete como id [R, se sigue por los 200 de los tests].

Además, una ruta acción-GET a la que le falte el dato de acción (o sin ruta resuelta) debe
responder 404 y no un error opaco [T, prueba unitaria sobre el controlador; comportamiento a
conservar: "acción desconocida ⇒ 404"].

### Campos de formulario observables
- Paso 1 (POST #3): `q` (término de búsqueda).
- Paso 3 (POST #5): `titular` (referencia opaca de 32 hex de esta sesión; **nunca** la clave
  real), `tipo` (valor de `TipoDeSolicitud`), `solicitante` (`titular` | `apoderado`, otros
  valores → error de validación), `detalle` (texto; "x" es demasiado corto → error),
  `credencial` (lo que presenta en el mesón; se pasa al `VerificadorIdentidad`),
  `acreditacion` (archivo; PDF o imagen; requerido de hecho para `apoderado`).
  Campos ignorados aunque se envíen: `titular_id`, `acreditacion_path`.
- Resolver (POST #10): `resultado` (valor de `EstadoDeSolicitud`, p.ej. `acogida`,
  `rechazada`), `fundamento`.
- Rectificar (POST #12): `valores[<campo rectificable>]`, `fundamento`.
- Suprimir (POST #14): `fundamento`.

---

## 3. Configuración (`config/arcop-panel.php`)

| Clave | Env | Defecto | Significado |
|---|---|---|---|
| `prefijo` | `ARCOP_PREFIJO` | `'privacidad'` | Prefijo de URL del panel |
| `middleware` | — | `['web','auth']` | Pila del adoptante; `web` imprescindible para sesión y `auth()->id()` |
| `layout` | — | `'arcop-panel::layouts.app'` | Layout que envuelve las pantallas; debe rendir `@yield('arcop')` o `$slot` y envolver en `.arcop-cuerpo` |
| `titulo` | — | `'Solicitudes de datos personales'` | Título de las pantallas |
| `buscador.minimo_caracteres` | — | `3` | Bajo esto no se consulta (mensaje "al menos 3 caracteres") |
| `buscador.maximo_resultados` | — | `20` | Tope de resultados mostrados [R; no hay test] |
| `buscador.throttle` | — | `'20,1'` | `intentos,minutos` para buscador y, en cubeta aparte, paso 2 |
| `alcance_del_cese` | `ARCOP_ALCANCE_DEL_CESE` | `null` | Qué deja de hacer el sistema ante un bloqueo; sin declarar, el panel lo dice en pantalla [R; no hay test] |
| `credencial.etiqueta` | — | `'Credencial que presenta'` | Etiqueta del campo `credencial` |
| `credencial.ayuda` | — | `null` | Texto de ayuda del campo |
| `ayuda_del_adoptante.texto` | — | `null` | Texto del enlace del sistema en la recepción |
| `ayuda_del_adoptante.ruta` | — | `null` | Nombre de ruta del adoptante; recibe la clave del titular como único parámetro |
| `permisos.ver` / `.recibir` / `.resolver` | — | constantes de `Permisos` | Nombres de las tres habilidades [?: las rutas usan las constantes directamente, no esta clave] |

### 3 bis. Migración publicable (opcional)
Agrega a `privacidad_bitacora` la columna `solicitud_ref` (`string(191)`, nullable,
indexada), generada STORED desde `datos->solicitud_id`. Solo actúa en `mysql`/`mariadb`; en
otro motor `up()`/`down()` son no-op [T]. Si la columna existe, la línea de tiempo del caso
debe filtrar por ella y no por la clave JSON [T]; si no existe, sigue funcionando con la
clave JSON [T]. No se aplica sola: publicable con `arcop-panel-migrations`.

---

## 4. Permisos

Strings exactos (`Hefesto\Arcop\Permisos`, `final class`):
- `Permisos::VER = 'arcop.ver'`
- `Permisos::RECIBIR = 'arcop.recibir'`
- `Permisos::RESOLVER = 'arcop.resolver'`
- `Permisos::todos(): array` → `['arcop.ver','arcop.recibir','arcop.resolver']` (en ese orden).

Reglas [T]:
- Los tres existen (`Gate::has`) desde que se instala el paquete, y deniegan por defecto:
  un funcionario autenticado sin mapeo recibe 403 en la bandeja y en el buscador.
- El paquete no pisa un `Gate::define` previo del adoptante.
- **Separación de funciones asertada ruta por ruta** (14 rutas): sin el permiso exigido y con
  los otros dos → 403; con solo el exigido → no 403.
  - VER: bandeja (#1), ficha (#6).
  - RECIBIR: buscador, búsqueda, paso 2, paso 3 (#2–#5).
  - RESOLVER: descarga del expediente (#7, a propósito RESOLVER y no VER), tomar, y las seis
    rutas de resolver/rectificar/suprimir (#8–#14).
- Mismo funcionario puede recibir y resolver si tiene ambos permisos, pero la página de
  resolución le avisa "Esta solicitud la recibiste tú" (no bloquea; solo advierte).

---

## 5. Requisitos no funcionales

| Requisito | Estado | Detalle observable |
|---|---|---|
| Ningún cambio de estado por GET | [T] | `GET …/tomar` → 405; `GET …/resolver` y `…/suprimir` → 200 sin cambiar estado ni borrar al titular |
| Sin enumeración del padrón | [T] | Búsqueda solo por POST con PRG; término no viaja en URL; `GET ?q=` no busca; mínimo de caracteres; throttle 20/1 min (429); paso 2 solo con referencia opaca `[0-9a-f]{32}` emitida a ESTA sesión; clave real o referencia ajena/inventada → 404; throttle propio del paso 2 en cubeta separada que no consume intentos del buscador; referencia y resultados se olvidan al recibir |
| Trazabilidad | [T] | Bitácora (`EntradaBitacora`, tabla `privacidad_bitacora`) con eventos `arcop.titulares.buscados` (cada búsqueda), `arcop.titular.consultado` (apertura paso 2; titular en el morph `titular_id`, funcionario en `user_id`, y **ni la clave ni el RUT** en `datos`), `arcop.expediente.descargado` (solo si la descarga fue exitosa), `solicitud.registrada`, `supresion.aplicada` |
| Línea de tiempo legible | [T] | En la ficha se muestran etiquetas en castellano ("Recepción de la solicitud"), nunca la clave del evento (`solicitud.registrada`) |
| Aislamiento multi-sistema | [T] | Todo filtrado por `privacidad.sistema`; otro sistema → 404 en todas las rutas con parámetro; no aparece en la bandeja |
| No secuestrar `{solicitud}` del adoptante | [T] | Una ruta del adoptante `/ajeno/{solicitud}` con binding implícito sigue resolviendo su propio modelo, incluso si hay una solicitud ARCOP con el mismo id |
| Archivo de acreditación seguro | [T] | Se sube (nunca ruta tipeada; `acreditacion_path` del cliente se ignora y queda `null`); se guarda en el disco de evidencia bajo `acreditaciones/` con nombre opaco que no conserva el nombre original; solo PDF o imagen (otro tipo → error en `acreditacion` sin tocar disco); si el módulo rechaza la solicitud, el archivo no queda huérfano; sin disco declarado → `AdoptanteIncompleto` |
| Descarga del expediente | [T] | JSON UTF-8, `Cache-Control: no-store`; 403 (no 500) si el tipo no da derecho o la solicitud fue rechazada; si la serialización falla, respuesta ≠ 200 y no se registra la descarga |
| Validación robusta | [T] | Valores manipulados de `tipo`/`solicitante` → 422-vía-sesión (errores en el campo), nunca 500; credencial que no acredita → error `modulo` con el mensaje del núcleo y nada se crea |
| Accesibilidad | [T] | Campo inválido marcado en el propio campo: `aria-invalid="true"`, mensaje con `id="detalle-error"`, `aria-describedby="detalle-ayuda detalle-error"` (patrón `<campo>-ayuda <campo>-error`); paginación con etiqueta "Paginación de solicitudes" y `aria-current="page"`; el buscador no usa `autofocus` |
| Paginación | [T] | 25 por página (26 solicitudes → la página 2 trae 1); vista propia sin clases Tailwind (no aparece `sm:hidden`); un solo `rel="next"`; cada fila contiene el texto "la solicitud N.º" |
| CSS acotado | [T] | Todo selector de `resources/css/arcop-panel.css` (incluidos los de `@media`) contiene `.arcop-`; ninguna regla global sobre elementos desnudos |
| Sin JavaScript / sin modales | [R] | Cada acción es página propia; compatible con CSP con nonce. **No hay test de CSP** |
| CSRF | [R implícito] | Los POST van por la pila `web`; **ningún test lo aserta** (Laravel omite CSRF en tests) |
| Escape de salida | [?] | **No hay test** de XSS/escape; asumirlo por Blade `{{ }}` y añadir test en la reescritura |
| Tema claro/oscuro y tokens | [R] | CSS sobre tokens `--hf-*` (hereda de `hefesto/laravel-ui` si está, valores propios si no); oscuro por `prefers-color-scheme`, `.dark` y `data-hf-theme="dark"`. **Ningún test lo aserta** |
| Contenedor `.arcop-cuerpo` | [R] | El layout del paquete envuelve el contenido en `.arcop-cuerpo`; layouts propios deben hacerlo |

---

## 6. Casos de aceptación de caja negra (HTTP)

Supuestos comunes salvo indicación: prefijo `privacidad`, `privacidad.sistema = S`, los tres
permisos concedidos, funcionario F autenticado, titular T de 40 años con documento D y
correo C, plazo 30 días.

**Autenticación y permisos**
1. Dado un anónimo, cuando pide la bandeja, entonces 302 a la ruta `login` del adoptante.
2. Dado F sin permisos mapeados, cuando abre la bandeja o el buscador, entonces 403.
3. Dada una instalación limpia, cuando se consulta el Gate, entonces existen los tres permisos.
4. Dado un adoptante que definió `arcop.ver` permitiendo, cuando el paquete arranca, entonces sigue permitiendo.
5. Para cada una de las 14 rutas: dado F con los dos permisos no exigidos, entonces 403.
6. Para cada una de las 14 rutas: dado F con solo el permiso exigido, entonces no 403.

**Recepción (pasos 1–3)**
7. Cuando F envía una búsqueda por POST, entonces 302 a la página del buscador sin query string, y el GET siguiente muestra los resultados.
8. Cuando F busca con menos de 3 caracteres, entonces ve "al menos 3 caracteres" y ningún titular.
9. Cuando F busca "Rocío", entonces ve a T y queda exactamente una entrada `arcop.titulares.buscados`.
10. Cuando F hace GET del buscador con `?q=…`, entonces 200 sin resultados y sin entrada de bitácora.
11. Cuando F hace 20 búsquedas en un minuto, entonces la 21.ª responde 429.
12. Cuando F ve resultados, entonces el enlace a T usa una referencia de 32 hex y nunca la clave de T.
13. Cuando F abre el paso 2 con la clave real de T, entonces 404.
14. Cuando F abre el paso 2 con una referencia inventada, entonces 404.
15. Cuando otro funcionario, en otra sesión, abre la referencia emitida a F, entonces 404.
16. Cuando F abre el paso 2 con su referencia, entonces 200 con el nombre de T y una entrada `arcop.titular.consultado` con titular y usuario en sus columnas y sin clave ni documento en `datos`.
17. Cuando F abre su referencia 20 veces, entonces la 21.ª es 429, y una búsqueda posterior sigue respondiendo 302.
18. Dado que T se borró tras la búsqueda, cuando F abre su referencia, entonces 404.
19. Dado `ayuda_del_adoptante` con texto y ruta, cuando F abre el paso 2, entonces ve el texto y un enlace a esa ruta con la clave de T; sin declarar, no aparece enlace.
20. Cuando F envía el paso 3 con su referencia y la credencial D, entonces 302, existe una solicitud de S en estado Recibida, registrada por F, que vence en 30 días.
21. Tras recibir, cuando F vuelve al buscador, no ve resultados; y la referencia usada da 404.
22. Cuando F envía el paso 3 con la clave real de T en `titular`, entonces error en `titular` y nada se crea.
23. Cuando la credencial no corresponde a T, entonces error `modulo` y nada se crea.
24. Cuando `tipo` o `solicitante` traen valores inventados, entonces error en ese campo y nada se crea.
25. Cuando `detalle` es demasiado corto, entonces error en `detalle`, y al reabrir el paso 2 el campo lleva `aria-invalid="true"`, el error `id="detalle-error"` y `aria-describedby="detalle-ayuda detalle-error"`.
26. Cuando el buscador se renderiza, entonces no contiene `autofocus`.

**Acreditación**
27. Cuando el cliente envía `acreditacion_path` como texto, entonces la solicitud se crea con acreditación nula.
28. Cuando un apoderado sube un PDF, entonces la ruta guardada empieza por `acreditaciones/`, no contiene el nombre original y el archivo existe en el disco de evidencia.
29. Cuando un apoderado no sube documento, entonces error `modulo` y nada se crea.
30. Cuando un apoderado sube un PDF pero la credencial no acredita, entonces error `modulo`, nada se crea y el disco queda vacío.
31. Cuando se sube un archivo que no es PDF ni imagen, entonces error en `acreditacion` y el disco queda vacío.
32. Dado `privacidad.disco_evidencia` nulo, cuando un apoderado sube documento, entonces `AdoptanteIncompleto` (mensaje con "disco") y nada se crea.

**Bandeja y ficha**
33. Dadas 26 solicitudes, cuando F abre la bandeja, entonces 200, "Paginación de solicitudes", `aria-current="page"`, un solo `rel="next"`, sin `sm:hidden`; la página 2 lista una.
34. Dada una solicitud movida a otro sistema, cuando F abre su ficha, entonces 404, y la bandeja no la muestra.
35. Dada una solicitud de otro sistema, cuando F pide ficha, expediente, resolver, suprimir, tomar, resolver-POST o suprimir-POST, entonces 404 en todas.
36. Dada una ruta del adoptante `/ajeno/{solicitud}`, cuando se pide con un id que también existe en ARCOP, entonces resuelve el modelo del adoptante.
37. Cuando F abre la ficha (segunda visita, ya sin aviso flash), entonces ve "Recepción de la solicitud" y no `solicitud.registrada`.
38. Dada una solicitud rechazada, cuando F abre la ficha, entonces ve "Este caso está cerrado como", no ve "Tomar el caso" ni la explicación sobre la copia.

**Resolución y acciones**
39. Cuando F hace GET de `…/tomar`, entonces 405; GET de `…/resolver` da 200 y el estado sigue Recibida.
40. Cuando F toma el caso y resuelve acogida con fundamento, entonces ambas responden 302 y el estado queda Acogida.
41. Cuando quien abre la resolución es quien recibió, ve "Esta solicitud la recibiste tú"; otro funcionario no lo ve.
42. Dada una rectificación, cuando F intenta resolverla como acogida desde la resolución, entonces error en `resultado` y no queda acogida.
43. Dada una rectificación, cuando F rectifica cambiando el correo, entonces 302, el titular tiene el nuevo correo y la solicitud queda acogida.
44. Dada una rectificación, cuando los valores enviados son iguales a los actuales, entonces error en `valores`.
45. Dada una supresión, cuando F abre `…/suprimir`, entonces ve "Hasta dónde llega el derecho de esta persona", el estado no cambia y T sigue existiendo.
46. Dada una supresión, cuando F envía `…/suprimir` con fundamento, entonces 302, T queda anonimizado, la solicitud acogida y existe una entrada `supresion.aplicada`.

**Expediente**
47. Dada una supresión, cuando F abre la ficha, no ve "Descargar el expediente" y sí "solo el acceso y la portabilidad"; y GET del expediente da 403.
48. Dado un acceso rechazado, cuando F pide el expediente, entonces 403.
49. Dado un acceso, cuando F pide el expediente, entonces 200, `application/json; charset=utf-8`, `Cache-Control` con `no-store` y una entrada `arcop.expediente.descargado`.
50. Dado un expediente que no se puede serializar a JSON, cuando F lo pide, entonces respuesta ≠ 200 y sin entrada de descarga.

**Adopción y empaquetado**
51. Con un binding de `BuscaTitulares` ausente, resolverlo lanza `AdoptanteIncompleto` con texto "no declaró cómo busca a los titulares"; análogo para `VerificadorIdentidad` ("identidad acreditada en su mesón").
52. `vendor:publish` con cada tag (config, views, css) termina bien y deja los archivos en `config/`, `resources/views/vendor/arcop-panel/` y `public/vendor/arcop-panel/arcop-panel.css`.
53. El `require` de composer.json es exactamente la lista de §1 y no hay `package.json`.
54. Todo selector del CSS publicado contiene `.arcop-`.
55. La migración del índice es no-op fuera de MySQL/MariaDB; con la columna `solicitud_ref` presente, la línea de tiempo filtra por ella.

---

## 7. Dependencias de `Hefesto\Shared\…`

Vistas en `use` de los tests o mencionadas en el README:

- `Hefesto\Shared\HefestoSharedServiceProvider`
- `Hefesto\Shared\Privacidad\Contratos\TitularDeDatos`
- `Hefesto\Shared\Privacidad\Contratos\BuscaTitulares`
- `Hefesto\Shared\Privacidad\Contratos\VerificadorIdentidad`
- `Hefesto\Shared\Privacidad\Contratos\PropagaSupresion`
- `Hefesto\Shared\Privacidad\SupresionSoloLocal`
- `Hefesto\Shared\Privacidad\ResultadoVerificacion` (constructor `(bool, string, array)`, `::fallida(string, string)`)
- `Hefesto\Shared\Privacidad\Solicitudes` (`registrar(titular, TipoDeSolicitud, string, ResultadoVerificacion)`)
- `Hefesto\Shared\Privacidad\TipoDeSolicitud` (casos usados: `Acceso`, `Rectificacion`, `Supresion`)
- `Hefesto\Shared\Privacidad\EstadoDeSolicitud` (`Recibida`, `Acogida`, `Rechazada`; `esAcogida()`)
- `Hefesto\Shared\Privacidad\BaseLicitud` (`FuncionLegal`)
- `Hefesto\Shared\Privacidad\ExportacionDeDatos` (`paraSolicitud(...)`)
- `Hefesto\Shared\Privacidad\Modelos\Solicitud` (atributos: `sistema`, `estado`, `user_registro_id`, `vence_en`, `titular_id`, `acreditacion_path`)
- `Hefesto\Shared\Privacidad\Modelos\EntradaBitacora` (`evento`, `titular_id`, `user_id`, `datos`; tabla `privacidad_bitacora`)
- `Hefesto\Shared\Privacidad\Modelos\Finalidad`
- `Hefesto\Shared\Privacidad\Ciclo\EtiquetaDeTitular` (`::de($titular)`)
- `Hefesto\Shared\Privacidad\Ciclo` (espacio de nombres de las reglas legales, README)
- `Bitacora::desvincular()` (mencionada en un comentario de test; FQCN no visible) [?]
- Config `privacidad.sistema`, `privacidad.disco_evidencia`, `privacidad.plazo_respuesta_dias`.

Símbolos propios del panel que forman contrato público: `Hefesto\Arcop\Permisos`,
`Hefesto\Arcop\AdoptanteIncompleto` (`faltaElBuscador()`, `faltaElVerificador()`),
`Hefesto\Arcop\ArcopPanelServiceProvider` (nombre en `extra.laravel`). Internos que los tests
tocan directamente y que la reescritura puede renombrar si ajusta esos tests:
`Hefesto\Arcop\Http\Controllers\AccionesController::formulario()`,
`Hefesto\Arcop\Bitacora\LineaDeTiempo::de()`.

---

## 8. Consumidores en `/home/cesar/Dev/personal`

Barrido con `git grep` sobre `origin/develop` y `origin/main` de 130 directorios (excluidos
`hefesto-arcop-open-gen-auditor`, `arcop-open-gen-auditor-sistema-completo`, `wt-*` y el
propio panel), patrón `laravel-arcop-panel|Hefesto\Arcop\`:

- **Ningún consumidor real**: ningún `composer.json` lo requiere y ningún código usa `Hefesto\Arcop\`.
- Menciones no funcionales: `hefesto-laravel-shared` (`docs/privacidad/modulo.md`, no leído
  por regla), `hefesto-laravel-ui` (`tests/DiffCamposTest.php:12`, comentario que dice que la
  pieza reutilizable sale del panel), `hefesto-pos` (`.superpowers/minimax/flujo-smoke-02/invocacion.txt`,
  listado de directorios en un log).
- Límite: solo se miraron esas dos refs remotas; ramas locales sin publicar no se revisaron.

## 9. Dudas abiertas

1. CSRF, CSP, escape de salida, `data-hf-theme`, `--hf-*` y `alcance_del_cese` en pantalla
   **no tienen test**: el contrato los hereda del README; la reescritura debería añadir tests.
2. `buscador.maximo_resultados` (20) no está asertado.
3. `permisos.*` de la config: las rutas usan las constantes directamente; no está claro si
   cambiar esa clave tiene efecto. Decidir en la reescritura (sugerencia: quitarla o usarla de verdad).
4. Respuestas de `GET …/rectificar` (solo se aserta "no 403") y redirección exacta tras cada POST
   (los tests solo piden "redirige", sin destino).
5. Estado tras "tomar" no se aserta (solo 302).
6. Validación "422" aparece solo como errores en sesión tras redirect (formularios web), no como JSON 422.
7. El texto "la solicitud N.º" por fila de la bandeja es la única pista del marcado de fila.
