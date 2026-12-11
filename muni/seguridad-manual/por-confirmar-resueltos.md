# Los 14 marcadores [POR CONFIRMAR] del manual: resueltos

> Verificador de contenido, solo lectura. Fecha: **5 de diciembre de 2026**.
> Manuales: `/home/cesar/Dev/reports/muni/seguridad-manual/manual-seguridad-graneros.md`.
> Marcadores exactos: `PENDIENTES.md` §2.
>
> **Cómo se verificó.** `git fetch origin` en `/home/cesar/Dev/muni/seguridad-graneros` y lectura del árbol remoto con
> `git show origin/develop:<ruta>` / `git show origin/main:<ruta>` / `git grep … origin/develop` (no se cambió de rama).
> Árboles usados: `origin/develop` = `b398cc00` (5-dic-2026) y `origin/main` = `b433ff78` (4-dic-2026).
> **Producción (solo lectura):** `ssh graneros` → `runuser -u app-seguridad -- … docker exec seguridad-graneros-app-frankenphp
> php artisan tinker --execute='…SELECT…'` (una sola consulta `SELECT` sobre la tabla `features`) y
> `cat /srv/app-seguridad/repo/.ultimo-sha-desplegado`. No se reinició nada, no se corrieron migraciones, no se tocaron
> interruptores.
> **Otro repo:** el panel del «catálogo de actualizaciones» NO está en `seguridad-graneros`: está en
> `/home/cesar/Dev/muni/dispositivos-graneros` (repo `dispositivos-graneros`, isla `app-dispositivos`), leído igual con
> `git show origin/develop:<ruta>`.
> **Ramas de la telefonía 1511** (fuera de `develop` y de `main`, en `/home/cesar/ai-worktrees/`): `seg-tel-r3`
> (`release3/telefonia-app`, `6c1d5982`), `seg-tel-f5b` (`feature/telefonia-1511-sala-transcripcion`, `9f6bf65f`),
> `seg-tel-lab` (`feature/telefonia-modo-laboratorio`, `b4a4694d`).

---

## Resumen

| # | Sección | Marcador original (cita literal) | Respuesta con evidencia | Texto final propuesto | Estado |
|---|---|---|---|---|---|
| 1 | 1.4 | «[POR CONFIRMAR: estado de `pwa-del-vecino` y `denuncia-en-react` en producción. Al 30 de noviembre de 2026 figuraban apagados.]» | `SELECT name, value FROM features` en producción: `pwa-del-vecino` = `false`, `denuncia-en-react` = `false` (scope `__laravel_null`, filas explícitas, 5-dic-2026). Los dos siguen **apagados**. | «Al 5 de diciembre de 2026, en producción: la app del vecino (`pwa-del-vecino`) está **apagada** y la denuncia en la página nueva (`denuncia-en-react`) está **apagada**. La denuncia se hace en el formulario simple y la app del vecino todavía no está instalada.» | RESUELTO |
| 2 | 2.2 | «[POR CONFIRMAR: que la guía de instalación vigente coincida con estos pasos.]» | La guía vigente es `docs/manual/roles/puesta-en-marcha-telefono.md` §2.0 (indexada en `docs/manual/roles/README.md`). Coincide paso a paso con la página real `/instalar` (`dispositivos-graneros`: `resources/views/instalar/pagina.blade.php:51,71,99,104,136` y `app/Http/Controllers/Catalogo/InstalarController.php`). Única diferencia: el manual dice «Ajustes»/«Permitir desde esta fuente» y la página dice «Configuración»/«instalar apps desconocidas». Además la app vigente es la **1.3.12**, no la 1.3.11. | «> La app versión 1.3.12 (4 de diciembre de 2026). La página `/instalar` es del sistema de dispositivos, no de este sistema. La guía vigente es «Puesta en marcha de un teléfono de patrulla» (docs/manual/roles/puesta-en-marcha-telefono.md, §2).» + cambiar el paso 4 por «toca «Configuración» y activa «instalar apps desconocidas» para tu navegador». | RESUELTO |
| 3 | 3.3 | «[POR CONFIRMAR: el nombre exacto de los botones del panel del catálogo de actualizaciones; ese panel no está en el repositorio del sistema.]» | El panel **sí existe**, en el repo `dispositivos-graneros`: `app/Filament/Resources/DispositivoResource.php` (grupo «Catálogo», entrada «Teléfonos», slug `telefonos`) y `…/Pages/ListDispositivos.php`. Botones: «Emitir código de inscripción» (`ListDispositivos.php:25`), «Dar de baja» (`DispositivoResource.php:80`), «Copiar enlace» (`resources/views/filament/catalogo/codigo-emitido.blade.php`), «Listo, ya lo anoté» (`ListDispositivos.php:100`). | «1. En el panel del catálogo de actualizaciones, en «Teléfonos», el administrador toca «Emitir código de inscripción». 2. El código sale con un QR y un enlace; se ven **una sola vez**. 3. Cuando el teléfono se pierde o se da de baja, el administrador del catálogo toca «Dar de baja» sobre esa fila.» | RESUELTO |
| 4 | 3.4 | «[POR CONFIRMAR: qué datos del teléfono guarda el catálogo de actualizaciones. El catálogo funcional no lo detalla.]» | `dispositivos-graneros`: `database/migrations/2026_10_01_000001_create_catalogo_tables.php` y `app/Models/Dispositivo.php`. Del teléfono: alias, tipo (personal/municipal), canal (estable/piloto), huella del token (HMAC), versión instalada, nivel de Android, **modelo (solo si es municipal)**, n.º de inventario (solo municipal), fecha de consentimiento y de última consulta. Del código: **solo el hash**. Ni RUT, ni nombre, ni teléfono del dueño. | «**Qué guarda:** un alias de trabajo (sin nombre de persona, por ejemplo «Móvil 3 – teléfono A»), si el teléfono es municipal o personal, el canal de actualización, la versión instalada, el nivel de Android y, solo en los municipales, el modelo y el n.º de inventario. El código de inscripción se guarda **cifrado como huella**, nunca en claro; también se guarda la huella (no la dirección) de la IP desde la que se usó. **Qué no guarda:** ni el RUT, ni el nombre, ni el teléfono de quien lo usa; y en un teléfono personal **no** se guarda el modelo. Al dar de baja, se borran los datos de uso y sólo queda la huella del token, para poder responder que el teléfono ya no está.**» | RESUELTO |
| 5 | 3.5 | «[POR CONFIRMAR: texto definitivo de esta subsección con Informática; el catálogo funcional no la desarrolla.]» | `docs/DESPLIEGUE.md` §«Desplegar» (líneas 194-298), §«Preflight» (383), §«Comprobar que quedó bien» (453), §«Despliegue con menos corte» (515); `docs/DESPLIEGUE-POST-MAIN.md` §0-§2. | Texto de 7 líneas en §3.5 (abajo). | RESUELTO |
| 6 | 3.6 | «[POR CONFIRMAR: qué significan exactamente «release 2» y «release 3» para la dirección, y el alcance de «F5b» y «3b»; el manual asume release 2 = lo que está en la rama de desarrollo y aún no en producción.]» | **El supuesto del manual quedó desactualizado.** `/srv/app-seguridad/repo/.ultimo-sha-desplegado` = `b433ff7847f60043bee324911dfb57de76d443d6` = `origin/main` (PR #407, 4-dic-2026) → «release 2» **ya está en producción** (APK `v1.3.12`, 4-dic-2026). La telefonía 1511 («release 3», «F5b», «3b») vive en ramas que **no** son ancestro de `develop` ni de `main` (`release3/telefonia-app` `6c1d5982`, `feature/telefonia-1511-sala-transcripcion` `9f6bf65f`, `feature/telefonia-modo-laboratorio` `b4a4694d`); `git grep 1511` en `origin/develop` no devuelve ni una línea de telefonía. | Tabla por fecha (abajo, §3.6). Se borran los nombres «release 2/3/F5b/3b»: son nombres de trabajo y la dirección no los conoce. | RESUELTO |
| 7 | 5.1 | «[POR CONFIRMAR: texto legal del pie del sitio. Hoy afirma que los datos se tratan según la Ley 21.719; debe decir que el sistema está preparado para esa ley. Ver sección 13.3.]» | El texto literal está en `resources/views/components/sitio/pie.blade.php:23` (igual en `main` y `develop`); el mismo problema en `resources/views/components/denuncia/marco.blade.php:170` y `resources/js/publico/components/denuncia/Marco.tsx:253`. Fórmula exigida: `seguridad-manual-prep/textos-ley-a-corregir.md` y `seguridad-pendientes-tras-release3.md`: «el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027» (Ley 21.855, D.O. 23-nov-2026, BCN idNorma 1230520). Hoy rige la Ley 19.628. | Pie (versión larga): «Los datos personales que se entregan en este sistema se tratan solo para el aviso que los pide. Hoy rige la Ley 19.628; el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.» Pie (versión corta, si no cabe): «… Hoy rige la Ley 19.628; el sistema está preparado para la Ley 21.719 (15 de octubre de 2027).» | RESUELTO |
| 8 | 6.5 | «[POR CONFIRMAR: texto definitivo, pendiente de validación jurídica.]» | El texto real está en `resources/js/consola/sala/avisoAlInformante.ts` (constante `AVISO_AL_INFORMANTE`), que se muestra en `resources/js/consola/components/sala/ModalDeRegistro.tsx:876`, dentro del desplegable «Informante (opcional)». | Texto citado abajo. **Es un borrador por declaración propia del código**; depende de Jurídica. | PARCIAL |
| 9 | 7.6 | «[POR CONFIRMAR: disponibilidad de esta función (se rotuló «3b»), cómo se enciende y qué texto exacto muestra en pantalla; el catálogo no lo detalla.]» | No es un interruptor de la tabla `features`: son variables de entorno. `config/telefonia.php` (rama `feature/telefonia-modo-laboratorio`): `modo_laboratorio` ← `TELEFONIA_MODO_LABORATORIO` (por omisión `false`) y `anexos_laboratorio` ← `TELEFONIA_ANEXOS_LAB` (por omisión lista vacía). Runbook en `docs/DESPLIEGUE.md` §«Modo laboratorio de la telefonía (prueba en producción)» (línea 3916). **No está en producción.** **Y la marca «de prueba» no se ve en pantalla**: `app/Data/Telefonia/Llamada1511Data.php` no expone `es_prueba` y `resources/js/consola/components/sala/TarjetaLlamada1511.tsx` no tiene ninguna ocurrencia de «prueba». | Encabezar la sección 7.6 como «Sección de una función que todavía no está publicada» y describir el mecanismo (abajo). | PARCIAL |
| 10 | 7.7 | «[POR CONFIRMAR: el plazo de 180 días figura como propuesto en el catálogo.]» | Implementado en la rama de release 3: `config/telefonia.php` → `'llamadas_dias' => 180` y `'transcripciones_dias' => 180`; comando `telefonia:purgar-llamadas` (`app/Console/Commands/PurgarLlamadas1511.php`, corta con `config('telefonia.llamadas_dias', 180)`) agendado a las **01:05** (`routes/console.php:215`); `telefonia:purgar-transcripciones` a las 01:20; `telefonia:purgar-pruebas --antes-de-horas=24` a las 01:35. Las llamadas **con** incidente se anonimizan con él: `incidentes:anonimizar-denunciantes` (01:15) pone a null `telefono_origen` y `telefono_indice` (`app/Console/Commands/AnonimizarDenunciantes.php:154-166`). | «Las llamadas del 1511 que no pasaron a un aviso se borran solas a los **180 días**. Las que sí pasaron a un aviso no se borran: se les quita el número de teléfono y el índice que lo buscaba, cuando el aviso se anonimiza. (El plazo de 180 días es el valor con que el sistema funciona; el plazo oficial lo fija la Municipalidad.)» | RESUELTO |
| 11 | 8.5 | «[POR CONFIRMAR: pasos de la lectura de patente por foto (interruptor `patente-por-foto`, PAT-15); el catálogo no los detalla.]» | `app/Jobs/ProcesarFotoDeTerreno.php:47-78` (lee la patente si el interruptor está encendido), `config/vision.php` (`confianza_minima` 0,8), `resources/app-terreno/ui/PatenteSugerida.tsx` (texto de pantalla), `app/Http/Controllers/Api/ProcedimientoController.php:342` (`POST …/patente`), `app/Filament/Resources/Procedimientos/Schemas/ProcedimientoInfolist.php:222-237` (lo que ve el panel). En producción el interruptor `patente-por-foto` está **apagado** (fila `features` = `false`). | 4 pasos (abajo, §8.5), más la advertencia de que la función está apagada. | RESUELTO |
| 12 | 9.4 | «[POR CONFIRMAR: quién será la persona encargada de Gestión de riesgo (la Municipalidad debe indicarlo, Ley 21.364).]» | **No está en el código y no se puede inventar.** El sistema sólo tiene el rol `gestion_riesgo` (`database/seeders/RolesSeeder.php:258-262`; permisos `view_any_incidente`, `view_incidente`, `agrupar_incidente`). `docs/DESPLIEGUE.md:1349-1350`: «Antes de asignárselo a alguien, la Muni tiene que confirmar quién es el encargado comunal de gestión del riesgo (Ley 21.364).» | «El rol «Gestión de riesgo» lo usa la persona que la Municipalidad designe como **encargada de gestión de riesgo** (Ley 21.364). While el municipio no designe a nadie, el rol queda sin asignar.» → redacción final abajo. | **DEPENDE DE CESAR** |
| 13 | 13.2 | «[POR CONFIRMAR: tabla de plazos de conservación por tipo de dato; el catálogo solo indica el plazo de las llamadas y el borrado nocturno.]» | Reconstruida desde `config/despacho.php`, `config/avisos.php`, `config/vecino.php`, `config/trazabilidad.php`, `config/privacidad.php`, `config/backup.php`, `routes/console.php` y los comandos `Purgar*` / `AnonimizarDenunciantes`. | Tabla de 17 filas (abajo, §13.2). | RESUELTO |
| 14 | Anexo C | «[POR CONFIRMAR: qué servicio corresponde a cada número 132 y 134 en el sitio público; el catálogo funcional nombra los números pero no su servicio. Los de esta tabla son los números nacionales usuales.]» | Los números están en el propio sitio público: `resources/views/sitio/preguntas-frecuentes.blade.php:38-64` (133 Carabineros, **134 PDI**, **132 Bomberos**, 131 Ambulancia (SAMU) y el teléfono de Seguridad Municipal, que sale de `app/Support/Publico/TelefonoDeEmergencia.php:32`, valor inicial 1511) y `resources/views/sitio/portada.blade.php:42`. | Tabla real (abajo, Anexo C). | RESUELTO |

**Balance:** 11 RESUELTO · 2 PARCIAL (6.5 y 7.6: el texto/mecanismo existe pero depende de Jurídica o de que se publique) ·
1 DEPENDE DE CESAR (9.4). Y un hallazgo que hay que aplicar sí o sí: **«release 2» ya está en producción desde el 4 de
diciembre de 2026**; el manual dice lo contrario en varios lugares.

---

## Detalle y evidencia por punto

### 1. Estado de `pwa-del-vecino` y `denuncia-en-react` en producción

Consulta de solo lectura en la isla `app-seguridad` (uid 1008), 5-dic-2026:

```
php artisan tinker --execute='foreach (DB::table("features")->orderBy("name")->get() as $f) { echo $f->name . " | " . $f->value . PHP_EOL; }'
```

```
denuncia-en-react     | false
pwa-del-vecino        | false
patente-por-foto      | false
```

Las dos filas existen con `scope = __laravel_null` y `value = false`: están **apagadas de forma explícita**, no por
omisión. `config/features.php:49` (`denuncia-en-react => false`) y `:116` (`pwa-del-vecino => false`) coinciden con el
estado real. El resto de interruptores, por si el manual los nombra: encendidos `boton-de-emergencia`,
`aviso-por-proximidad`, `escalar-por-prioridad`, `exigir-telefono-identificado`, `geocerca-de-terreno`,
`grabacion-de-terreno`, `iconos-de-vehiculos`, `incidentes-en-tiempo-real`, `ingreso-con-huella`,
`medicion-de-terreno`, `metodo-fuerte-para-administradores`, `rastro-nativo-captura`, `rastro-nativo-de-terreno`,
`segundo-factor-de-terreno`, `un-reportero-por-turno`; apagados `consola-react`, `cierre-por-inactividad`,
`mapas-del-panel`, `difuminado-de-caras`, `eventos-de-camaras`, `sugerencia-de-mismo-hecho`,
`tablero-de-gestion-ampliado`, `version-nueva-en-pantallas`, `texto-legal-del-correo`.

**Texto final propuesto (1.4):**
> Al 5 de diciembre de 2026, en producción: la **app del vecino** (`pwa-del-vecino`) está **apagada** y la **denuncia
> en la página nueva** (`denuncia-en-react`) está **apagada**. Lo que el vecino usa hoy es el formulario simple de
> denuncia; la app del vecino todavía no está instalada para nadie.

### 2. La guía de instalación vigente coincide con `/instalar`

Guía vigente: `docs/manual/roles/puesta-en-marcha-telefono.md`, §2.0 «La forma más simple: la página «Instalar la app de
terreno»» (indexada en `docs/manual/roles/README.md:21`).

Página real (repo `dispositivos-graneros`):

| Paso del manual (2.2) | Página real (`resources/views/instalar/pagina.blade.php`) | ¿Coincide? |
|---|---|---|
| «Escanea el código QR … o abre la ruta `/instalar` y escribe el «Código de inscripción»» | `InstalarController::formulario()` (prellena con `?c=`), etiqueta «Código de inscripción» (`:118`) | Sí |
| «Toca «Verificar código». Esto no gasta el código.» | Botón «Verificar código» (`:136`); pie «Verificar el código no lo gasta: se usa recién cuando inscribes el teléfono desde la app.» (`:141`) | Sí |
| «Toca «Descargar la app». El enlace de descarga vale 10 minutos.» | Botón «Descargar la app» (`:71`); `config('catalogo.descarga_minutos', 10)` | Sí |
| ««Tu código sirve: descarga la app», con el nombre, la Versión y el Tamaño.» | `<h1>Tu código sirve: descarga la app</h1>` (`:51`); «Versión» (`:65`) y «Tamaño» (`:67`) | Sí |
| «Abre el archivo descargado (APK). Si Android lo pide, toca «Ajustes» y activa «Permitir desde esta fuente».» | «Abre el archivo descargado. … toca **Configuración** y activa **«instalar apps desconocidas»** para tu navegador.» (`:83`) | **Parcial**: el texto real dice «Configuración» / «instalar apps desconocidas» |
| «Toca «Instalar».» | «Vuelve atrás y toca **Instalar**.» (`:83`) | Sí |
| Errores: «No pudimos verificar el código.» / «Demasiados intentos…» / «Todavía no se puede descargar» | `InstalarController::CODIGO_INVALIDO` (mismo mensaje para código inexistente, vencido o usado); respuesta 429 «Demasiados intentos…»; `<h1>Todavía no se puede descargar</h1>` (`:99`) | Sí |

**Texto final propuesto (2.2):** cambiar el paso 4 por «Abre el archivo descargado. Si el teléfono avisa que no puede
instalarlo, toca «Configuración» y activa «instalar apps desconocidas» para tu navegador. Vuelve atrás y toca «Instalar».»,
y reemplazar la nota por:
> > La app versión 1.3.12 (4 de diciembre de 2026). La página `/instalar` es del sistema de dispositivos de la
> > Municipalidad, no de este sistema. La guía vigente es «Puesta en marcha de un teléfono de patrulla»
> > (`docs/manual/roles/puesta-en-marcha-telefono.md`, §2).

### 3. Nombre exacto de los botones del panel del catálogo de actualizaciones

El panel **no está en `seguridad-graneros`**: el catálogo de actualizaciones es el servicio externo
`dispositivos-graneros` (isla `app-dispositivos`, API `/catalogo/v1`), como consta en
`seguridad-graneros:docs/DESPLIEGUE.md:2124` y en `seguridad-graneros:app/Http/Controllers/Api/DescargaApkTerrenoController.php:18`.

| Elemento | Nombre EXACTO | Archivo:línea (repo `dispositivos-graneros`) |
|---|---|---|
| Entrada del panel | «Teléfonos» (grupo «Catálogo», ruta `/admin/telefonos`) | `app/Filament/Resources/DispositivoResource.php:36-44` |
| Botón para dar de alta un teléfono | «Emitir código de inscripción» | `app/Filament/Resources/DispositivoResource/Pages/ListDispositivos.php:25` |
| Diálogo del código | «Código de inscripción» (con el código, el QR y el enlace) | `ListDispositivos.php:98` + `resources/views/filament/catalogo/codigo-emitido.blade.php` |
| Botón del diálogo | «Copiar enlace» (y «Listo, ya lo anoté» para cerrar) | `codigo-emitido.blade.php` / `ListDispositivos.php:100` |
| Botón de baja | «Dar de baja» (pide confirmación) | `app/Filament/Resources/DispositivoResource.php:80` |
| Confirmación de la baja | Aviso ««{alias}» dado de baja» | `DispositivoResource.php:88` |
| Filtros | «Tipo», «Sin consultar en 48 h» | `DispositivoResource.php:66-74` |
| Columnas | «Alias», «Tipo», «Canal», «Versión (versionCode)», «Android (API)», «Modelo», «Inventario», «Última consulta», «Estado» (Activo / Dado de baja) | `DispositivoResource.php:48-63` |

**El paso 1 del manual (3.3) es correcto**: «Dar de baja». El paso 2 también: «Revocar acceso de terreno» existe en
`seguridad-graneros:app/Filament/Resources/UserResource.php:357` (etiqueta literal) y `:361` (título del diálogo).

**Texto final propuesto (3.3):**
> **Pasos.**
> 1. En el panel del catálogo de actualizaciones, en «Teléfonos», el administrador toca «Emitir código de inscripción».
> 2. Elige si el teléfono es municipal o personal, escribe un alias (sin nombre de persona, por ejemplo «Móvil 3 –
>    teléfono A») y, si es municipal, el n.º de inventario. Toca «Emitir código de inscripción».
> 3. El código, su QR y su enlace de instalación se muestran **una sola vez** y vencen a las 24 horas. Entrégalos
>    sólo a quien inscribe el teléfono.
> 4. Cuando el teléfono se pierde o se da de baja, el administrador del catálogo toca «Dar de baja» sobre la fila.

### 4. Qué guarda el catálogo y qué no

Tabla `dispositivos` (`dispositivos-graneros:database/migrations/2026_10_01_000001_create_catalogo_tables.php:35-52`) y
modelo `app/Models/Dispositivo.php:18-47`:

| Campo | Qué es | ¿Se guarda en un teléfono personal? |
|---|---|---|
| `alias` | Alias de trabajo, «sin el nombre de la persona» (`ListDispositivos.php:45-47`) | Sí |
| `tipo` | `personal` / `municipal` | Sí |
| `canal` | `estable` / `piloto` | Sí |
| `token_hash` | HMAC-SHA256 del token del aparato (`Dispositivo::hashDeToken()`); nunca el token en claro | Sí |
| `version_code` | Versión de la app instalada | Sí |
| `android_sdk` | Nivel de Android (API) | Sí |
| `modelo` | Modelo del teléfono | **No**: `registrarConsulta()` sólo lo escribe si `tipo === Municipal` (`Dispositivo.php:113-115`) |
| `inventario` | N.º de inventario | Sólo municipal |
| `consentimiento_en` / `consentimiento_texto_version` | Cuándo y con qué versión del texto aceptó | Personal |
| `ultima_consulta_en` | Última vez que el teléfono preguntó por versiones | Sí |
| `dado_de_baja_en` / `dado_de_baja_por` | Baja y quién la hizo | Sí |

Tabla `codigos_de_inscripcion` (`:54-70`): **`codigo_hash`** (nunca el código en claro), `tipo`, `alias`, `canal`,
`inventario`, `expira_en`, `usado_en`, `dispositivo_id`, `emitido_por` y **`ip_hash`** (huella de la IP, no la dirección).
El código se muestra una vez y «la base solo guarda su hash» (`ListDispositivos.php:76-77`).

Al dar de baja (`Dispositivo::darDeBaja()`): se ponen a null `version_code`, `android_sdk` y `ultima_consulta_en`; el
hash del token **se conserva** «SOLO para contestar 410» (docblock del modelo).

**Texto final propuesto (3.4):** el de la tabla de arriba.

### 5. Texto definitivo de «Cómo se despliega una versión nueva del sistema»

Fuentes: `docs/DESPLIEGUE.md` §«Desplegar» (194-298), §«Preflight: comprobar antes de reiniciar los contenedores» (383),
§«Comprobar que quedó bien» (453), §«Despliegue con menos corte» (515), §«Migraciones: nunca solas» (804),
§«Respaldo del despliegue» (255-280); `docs/DESPLIEGUE-POST-MAIN.md` §0-§2.

**Texto final propuesto (3.5) — para la dirección, sin jerga:**
> **Cómo se despliega una versión nueva del sistema**
>
> 1. Nada se instala a mano: cuando una versión queda aprobada, se integra a la rama principal (`main`) y el sistema
>    la despliega solo, de madrugada, con un flujo automático que primero la prueba.
> 2. Antes de tocar nada se toma un **respaldo** de la base de datos y se comprueba que ese respaldo sirve.
> 3. Si la versión trae cambios de estructura en la base, el despliegue **se detiene** y avisa: esos cambios se aplican
>    en una ventana acordada, con su propia revisión. Nunca se aplican solos.
> 4. El despliegue levanta la versión nueva, comprueba que la central esté sana y deja el sistema en servicio. Si algo
>    falla, vuelve solo a la versión anterior y avisa.
> 5. La app de terreno (el APK del teléfono) es un caso aparte: se publica como una versión numerada (la última al
>    4 de diciembre de 2026 es la **1.3.12**) y cada teléfono la baja por su cuenta desde el catálogo de
>    actualizaciones, sin que nadie tenga que ir a instalarla.
> 6. Después del despliegue se revisan los indicadores de salud del sistema; si algo sale mal, el personal de
>    Informática lo ve en el panel «Salud del sistema».
> 7. En cada despliegue se borran los respaldos con más de 37 días, para no dejar copias de datos de vecinos por más
>    tiempo del necesario.

### 6. Qué significan «release 2», «release 3», «F5b» y «3b»

Hecho verificado: **«release 2» ya está en producción**.

- `/srv/app-seguridad/repo/.ultimo-sha-desplegado` = `b433ff7847f60043bee324911dfb57de76d443d6`
  = `origin/main` (`Merge pull request #407 from Graneros-Municipalidad/develop`, 2026-12-04) = tag `v1.3.12`.
- El APK publicado ese día es `v1.3.12` (`terreno-graneros-1.3.12.apk`); la 1.3.11 es del 29-nov.
- «Release 2» = el conjunto de cambios que estaba en `develop` y que llegó a `main` el 4-dic-2026: código de
  seguimiento de la denuncia con enlace y QR, modal «Registrar incidente» en la sala, método fuerte para
  administradores, restablecer el segundo factor, ingreso con huella, agrupar avisos del mismo hecho, rol «Gestión de
  riesgo» y la app de terreno 1.3.12.
- «Release 3» = **toda** la telefonía 1511 en la sala (franja «Sonando», lista «Llamadas del 1511», «Registrar desde
  esta llamada»). Rama `release3/telefonia-app` (`6c1d5982`), que **no** es ancestro de `develop` ni de `main`:
  `git grep 1511 origin/develop -- app resources routes config` no devuelve ninguna línea de telefonía.
- «F5b» = la **transcripción en vivo** de la llamada. Rama `feature/telefonia-1511-sala-transcripcion` (`9f6bf65f`),
  fuera de `develop`. Va con el interruptor `transcribir_llamadas`, que nace apagado y no se enciende sin validación de
  Jurídica.
- «3b» = el **modo laboratorio** de la telefonía y los ajustes de diseño de la llamada. Rama
  `feature/telefonia-modo-laboratorio` (`b4a4694d`), fuera de `develop`.

**Texto final propuesto (3.6) — la tabla se reemplaza entera:**
> **3.6 Novedades por versión**
>
> | Desde | Qué se añadió |
> |---|---|
> | 4 de diciembre de 2026 (versión 1.3.12) | El código de seguimiento de la denuncia, con su enlace y su código QR; el modal «Registrar incidente» en la sala; el método fuerte para administradores; el restablecimiento del segundo factor; el ingreso con huella; la agrupación de avisos del mismo hecho; el rol «Gestión de riesgo»; y la app de terreno 1.3.12. |
> | Próxima versión de la sala (aún no publicada) | La telefonía 1511: la franja de llamada entrante, la lista «Llamadas del 1511» y el botón «Registrar desde esta llamada». Con ella llega también el modo laboratorio, que sirve para probar la central en horario de servicio. |
>
> La transcripción en vivo de la llamada no viene con ninguna versión publicada: está en revisión en Asesoría Jurídica
> y, mientras tanto, no se usa.

Y en la línea 13 (la convención que explica las marcas de versión), reemplazar por:
> - Las funciones que se publicaron después de la primera versión dicen la fecha en que llegaron. La única sección con
>   funciones que todavía no están instaladas es la 7 (Telefonía 1511).

### 7. Texto legal del pie público

Texto literal actual (`resources/views/components/sitio/pie.blade.php:23`, idéntico en `main` y `develop`):
> «Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el aviso que los pide.»

Base normativa: la **Ley 21.855** (D.O. 23-nov-2026, BCN idNorma 1230520) fijó la entrada en vigencia de la Ley 21.719
el **15 de octubre de 2027**; hoy rige la **Ley 19.628**. Fórmula exigida (literal, en
`seguridad-manual-prep/textos-ley-a-corregir.md` y `seguridad-pendientes-tras-release3.md`):
«el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027». Nunca «ya cumple» ni
«ya rige».

**Texto final propuesto (5.1):**
> El pie del sitio dice hoy: «Los datos personales que se entregan en este sistema se tratan solo para el aviso que los
> pide. Hoy rige la Ley 19.628; el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de
> 2027.»
> (Si el pie no cabe en una línea, la versión corta: «… Hoy rige la Ley 19.628; el sistema está preparado para la Ley
> 21.719 (15 de octubre de 2027).»)

**Nota de coherencia (no es parte de este punto, pero lo vuelve necesario):** el mismo texto aparece en
`resources/views/components/denuncia/marco.blade.php:170` y en `resources/js/publico/components/denuncia/Marco.tsx:253`
(«…de acuerdo con la Ley 21.719 sobre protección de datos personales»). Si se cambia el pie y no esos dos, el vecino
lee textos distintos según tenga o no JavaScript. Los tres deben quedar idénticos en la parte del marco legal.

### 8. Texto de aviso al informante

Texto real (`resources/js/consola/sala/avisoAlInformante.ts`, constante `AVISO_AL_INFORMANTE`, idéntica en `main` y
`develop`):

> «Sus datos se usan solo para atender este aviso y contactarlo si hace falta. Puede no darlos.»

Dónde se muestra (`resources/js/consola/components/sala/ModalDeRegistro.tsx:876`), dentro del desplegable
«Informante (opcional)» del modal «Registrar incidente»:

> «Dilo en voz alta antes de anotar sus datos: «Sus datos se usan solo para atender este aviso y contactarlo si hace
> falta. Puede no darlos.»»

**Es un borrador, y el propio código lo dice** (docblock de `avisoAlInformante.ts`):
> «PENDIENTE de validación jurídica / de César (decisión P4 del spec 2026-11-30-registrar-incidente-en-sala-design.md):
> es el texto por defecto.»

No confundir con otros dos textos, también borradores y con otro propósito:
`config/privacidad.php` → `aviso_denuncia` (aviso de privacidad del formulario de denuncia) y `aviso_correo_vecino`
(texto de la casilla «Avísame por correo», que **no se muestra** porque el interruptor `texto-legal-del-correo` está
apagado).

**Texto final propuesto (6.5):**
> - El texto de aviso al informante dice: «Sus datos se usan solo para atender este aviso y contactarlo si hace falta.
>   Puede no darlos.» El operador lo dice **en voz alta** antes de anotarlos. (Texto en revisión por Asesoría Jurídica.)

**Estado: PARCIAL** — el texto existe y está citado; la validación jurídica depende de César/Jurídica.

### 9. Modo laboratorio (3b)

**Cómo se enciende** (no es un interruptor de la tabla `features`; son variables de entorno del servidor):

| Variable | Qué es | Por omisión |
|---|---|---|
| `TELEFONIA_MODO_LABORATORIO` | Interruptor del modo | Apagado (`false`) |
| `TELEFONIA_ANEXOS_LAB` | Anexos de prueba que se aceptan (separados por comas; de ejemplo `999,999-cesar,101web`) | Vacío |
| `TELEFONIA_REDES` | Redes desde las que se acepta la llamada | `127.0.0.1/32,100.64.0.0/10` |
| `TELEFONIA_HMAC_SECRETO` | Secreto de la firma (Asterisk y servidor) | Sin valor: la API rechaza todo |

Fuente: `config/telefonia.php` (rama `feature/telefonia-modo-laboratorio`, `b4a4694d`) y runbook
`docs/DESPLIEGUE.md` §«Modo laboratorio de la telefonía (prueba en producción)» (línea 3916). Encenderlo exige además
aplicar a mano dos migraciones (`2026_12_01_120000_agregar_es_prueba_a_llamadas_1511`,
`2026_12_01_130000_agregar_es_prueba_a_incidentes`), rehacer la caché de configuración y recargar los workers de Octane.
**«Encender el modo en producción es una DECISIÓN de César, no un despliegue.»**

**Qué pasa cuando está encendido:** la API acepta **sólo** las llamadas cuyo anexo de origen está en la lista (el anexo
lo manda el dialplan desde el endpoint PJSIP, no el callerid); las demás reciben el mismo 403 que un rechazo por red, sin
decir por qué. Las llamadas aceptadas quedan marcadas `llamadas_1511.es_prueba` y los incidentes que nacen de ellas
`incidentes.es_prueba`: **no cuentan** en los reportes, en el mapa de calor ni en las estadísticas del panel, pero **sí
se ven** en la Sala y en la ficha.

**Qué texto muestra:** aquí está el problema. La marca existe en la base y en los reportes, pero **no se ve en
pantalla**: `app/Data/Telefonia/Llamada1511Data.php` (líneas 28-45) no expone `es_prueba` entre sus campos, y
`resources/js/consola/components/sala/TarjetaLlamada1511.tsx` no tiene **ninguna** ocurrencia de «prueba» (0 coincidencias
con `grep -c -i`). Por eso la captura 75 del plan («Llamada de prueba marcada») **no se puede tomar tal como está
descrita**: en pantalla no aparece ninguna marca.

**Disponibilidad:** la función **no está publicada**. `origin/develop` y `origin/main` no tienen ni una línea de la
telefonía 1511.

**Texto final propuesto (7.6):**
> > **Todavía no está publicada.** El modo laboratorio de la central viene con la próxima versión de la sala. Cuando se
> > publique, esta sección explicará cómo se enciende y qué muestra.
>
> **Para Informática (con la función publicada).** Con el modo laboratorio encendido, la central acepta **sólo** las
> llamadas que llegan de los anexos de prueba que se declararon al habilitarlo; cualquier otra llamada se rechaza sin
> dar explicaciones. Las llamadas de prueba y los avisos que nacen de ellas quedan marcados como de prueba en la base
> y **no se cuentan** en los reportes, en el mapa de calor ni en las estadísticas; sí se ven en la Sala, para que la
> prueba se pueda seguir. Al terminar la prueba, una purga automática se lleva lo que quedó marcado.

**Estado: PARCIAL** — el mecanismo está documentado y verificado, pero la función no existe en producción y la «marca de
prueba» no es visible en pantalla (si se quiere que lo sea, es un cambio de código).

### 10. Plazo de 180 días de purga de llamadas

- **Implementado, valor 180.** `config/telefonia.php` (rama de release 3): `'llamadas_dias' => 180` y
  `'transcripciones_dias' => 180`, ambos con el comentario «MECANISMO, no la decisión».
- Comando `telefonia:purgar-llamadas` (`app/Console/Commands/PurgarLlamadas1511.php:31`): corta con
  `now()->subDays((int) config('telefonia.llamadas_dias', 180))` y borra **sólo** las llamadas **sin incidente** y ya
  terminadas (`Finalizada` o `NoContestada`); una en curso nunca se toca.
- Agendado **todos los días a la 01:05** (`routes/console.php:215`), antes del respaldo de la 01:30. Las transcripciones
  a la 01:20; la purga de la prueba a la 01:35.
- Las llamadas **con** incidente no se borran: `incidentes:anonimizar-denunciantes` (01:15) les pone a null
  `telefono_origen` y `telefono_indice` (`app/Console/Commands/AnonimizarDenunciantes.php:154-166`), conservando la fila
  como estadística de la central.
- **No está en producción** (rama no integrada). Cuando lo esté, el plazo de 180 días es el valor con que el sistema
  funciona, no un plazo oficialmente aprobado.

**Texto final propuesto (7.7):**
> **7.7 Plazos y purga de llamadas**
>
> Es automático. Las llamadas del 1511 que no pasaron a un aviso se borran solas a los **180 días**. Las que sí pasaron a
> un aviso no se borran: cuando el aviso se anonimiza, a la llamada se le quita el número de teléfono y el índice que lo
> buscaba, y queda sólo como statistic de la central. La transcripción en vivo, cuando exista, se purga con el mismo
> plazo de 180 días.

### 11. Lectura de patente por foto (PAT-15)

El flujo real:

1. **La foto la toma el patrullero** dentro del procedimiento (el procedimiento ya pide fotos); al guardarse, el
   servidor encola `ProcesarFotoDeTerreno` (`app/Jobs/ProcesarFotoDeTerreno.php:47`).
2. **El sistema lee la patente**: si el interruptor `patente-por-foto` está encendido, el trabajo llama al microservicio
   `vision` (`$vision->leerPatente($binario)`), guarda `patente_leida`, `patente_confianza` y `patente_leida_en`, y avisa
   a la ronda con el evento `FotoProcesada` (`:73-78`, `:113`).
3. **En la app aparece una sugerencia, nunca una patente escrita sola**: recuadro «**Patente leída de la foto (revísala)**»
   y, si la confianza es menor que 0,8 (`config/vision.php`, `confianza_minima`), se le agrega «· confianza baja».
4. **La persona acepta o corrige**: si está bien, toca «**Usar esta patente**»; si no, corrige el texto y toca «**Guardar
   corrección**». El formato tiene que ser chileno (cuatro letras y dos números, o dos letras y cuatro números); si no,
   aparece «Revisa la patente: cuatro letras y dos números, o dos letras y cuatro números.»; sin señal, «No se pudo
   guardar. Revisa la señal y vuelve a intentarlo.» (todo en `resources/app-terreno/ui/PatenteSugerida.tsx`).
   En el panel, la ficha del procedimiento muestra «Patente confirmada: XXYYZZ por {persona}» o «Patente leída: … (confianza
   baja)» (`app/Filament/Resources/Procedimientos/Schemas/ProcedimientoInfolist.php:222-237`).

**Estado de la función:** apagada. En producción `patente-por-foto` = `false` (fila de `features` verificada hoy), y en
`config/features.php` nace apagada.

**Texto final propuesto (8.5), fourth bullet:**
> - **Patente por foto.** Hoy **no está habilitada**: el interruptor `patente-por-foto` está apagado. Cuando se encienda,
>   el procedimiento funciona así: (1) el patrullero toma la foto del vehículo; (2) el sistema lee la patente y se la
>   propone, marcada «confianza baja» si no está seguro; (3) el patrullero la revisa y toca «Usar esta patente» o
>   escribe la correcta y toca «Guardar corrección»; (4) queda en la ficha del procedimiento como «Patente confirmada».
>   **El sistema nunca escribe una patente por su cuenta**: siempre la acepta o la corrige una persona.

### 12. Persona encargada de Gestión de riesgo

**No está en el código**, y no se puede inventar. Lo que sí existe:

- El **rol** `gestion_riesgo` («Gestión de riesgo»), creado por la siembra
  (`database/seeders/RolesSeeder.php:258-262`) con los permisos `view_any_incidente`, `view_incidente` y
  `agrupar_incidente`. Ve sólo los incidentes del grupo «Emergencias» (`app/Support/Despacho/AlcanceDeIncidentes.php`),
  no entra a la sala, no despacha, no cancela, no borra (`RolesSeeder.php:314-317`).
- La instrucción explícita (`docs/DESPLIEGUE.md:1349-1350`):
  > «**Antes de asignárselo a alguien, la Muni tiene que confirmar quién es el encargado comunal de gestión del riesgo
  > (Ley 21.364).**»

**Texto final propuesto (9.4)** — sin inventar un nombre:
> La persona encargada de la gestión de riesgo (la que designe la Municipalidad conforme a la Ley 21.364) usa el rol
> «Gestión de riesgo» del panel: entra al sistema, ve los avisos del grupo «Emergencias» y los agrupa cuando son el
> mismo hecho; no opera la central ni despacha patrullas. **Mientras la Municipalidad no designe a nadie, el rol queda sin
> asignar.**
>
> *Para la versión con nombre: « Gestión de riesgo — {nombre, cargo y unidad}».*

**Estado: DEPENDE DE CESAR** — falta la decisión de la Municipalidad (quién y con qué cargo). El resto del texto ya puede
quedar cerrado.

### 13. Tabla de plazos de conservación por tipo de dato

Reconstruida con los valores reales del código (`origin/develop`, es decir, lo que corre en producción salvo la
telefonía). Los valores entre paréntesis son variables de entorno: se pueden cambiar sin desplegar código.

| Dato | Plazo | Cómo se borra | Fuente |
|---|---|---|---|
| RUT, teléfono, correo e identidad del denunciante de un aviso resuelto | **180 días** | `incidentes:anonimizar-denunciantes`, todos los días 01:15 | `config/despacho.php` `denuncia_conservacion_dias` (`DESPACHO_DENUNCIA_CONSERVACION_DIAS`) |
| Rastro GPS de los móviles | **30 días** | `vehiculos:purgar-rastro`, 00:30 | `config/despacho.php` `rastro_dias` (`DESPACHO_RASTRO_DIAS`) |
| Fotos de evidencia (cierre de incidente), de procedimiento y adjuntas del vecino | **180 días** | `vehiculos:purgar-rastro` (00:30) | `config/despacho.php` `fotos_dias` |
| Foto del odómetro (respaldo de combustible) | **365 días** | ídem | `config/despacho.php` `fotos_dias` |
| Audio de la intervención | **180 días** | `vehiculos:purgar-rastro` | `config/despacho.php` `audio_dias` |
| Dictado por voz (texto) | **1 día** | ídem | `config/despacho.php` `audio_dias` |
| Capturas de cámara: descartada | **7 días** | `vehiculos:purgar-rastro` | `config/despacho.php` `capturas_dias` (`CAPTURAS_DESCARTADAS_DIAS`) |
| Capturas de cámara: confirmada | **180 días** | ídem | `config/despacho.php` `capturas_dias` (`CAPTURAS_CONFIRMADAS_DIAS`) |
| Avisos del CAD | **90 días** | `avisos:purgar`, 00:15 | `config/avisos.php` `conservar_dias` (`AVISOS_CONSERVAR_DIAS`) |
| Bitácora del canal del vecino (`activity_log`) | **180 días** | `activitylog:clean vecino`, 01:25 | `config/vecino.php` `bitacora_dias` (`VECINO_BITACORA_DIAS`) |
| Registro de avisos al vecino (sin datos personales) | **12 meses** | `model:prune`, 02:10 | `config/vecino.php` `registro_avisos_meses` |
| Teléfono del vecino (PWA) sin uso | **90 días** | `vecino:purgar`, 01:20 | `config/vecino.php` `cookie.dias` |
| Vínculo teléfono↔aviso y respuesta del vecino | **180 días** (mismo plazo del denunciante) | `vecino:purgar` | `config/despacho.php` `denuncia_conservacion_dias` |
| Enlace mágico de la app del vecino | **15 minutos** | `vecino:purgar` | `config/vecino.php` `enlace_magico.minutos` |
| Token de API | **7 días** | `sanctum:prune-expired --hours=168` | `routes/console.php:139` |
| Trabajos fallidos de la cola (guardan sus argumentos) | **30 días** | `queue:prune-failed --hours=720` | `routes/console.php:217` |
| Respaldos de la base | **37 días** (7 con todo + 30 con uno por día) | `backup:clean`, 01:00 | `config/backup.php:365,372` |
| **Llamadas 1511 sin incidente** | **180 días** (aún no publicado) | `telefonia:purgar-llamadas`, 01:05 | `config/telefonia.php` `llamadas_dias` (rama release 3) |
| **Transcripción en vivo** | **180 días** (aún no publicado) | `telefonia:purgar-transcripciones`, 01:20 | `config/telefonia.php` `transcripciones_dias` |
| **Llamadas e incidentes de la prueba de laboratorio** | **24 horas** | `telefonia:purgar-pruebas`, 01:35 | `routes/console.php:276` |
| Borrador local del modal «Registrar incidente» (en el navegador) | **2 horas** | al guardar o al cerrar la sesión | front-end |

**Y tres que NO tienen plazo (las purgas están apagadas a propósito, esperando una decisión del municipio):**

| Dato | Estado | Fuente |
|---|---|---|
| Registro de lecturas de fichas | **Sin plazo definido** → `lecturas:purgar` no borra nada | `config/trazabilidad.php` `lecturas.conservar_dias` (vacío) |
| Teléfonos de terreno (rastro de acceso) | **Sin plazo definido** → `terreno:purgar-telefonos` no borra nada | `config/trazabilidad.php` `telefonos_de_terreno.conservar_dias` (vacío) |
| Espejo de personas (copia de quien aparece en un incidente) | **Sin plazo definido** → el mecanismo de retención no vence a nadie | `config/privacidad.php` `retencion_espejo_dias` (vacío) |

**Texto final propuesto (13.2):** reemplazar el marcador por la tabla anterior, precedida de:
> **13.2 Qué datos se guardan, cuánto tiempo y cómo se borran**
>
> La tabla siguiente muestra los plazos con que el sistema funciona hoy. Son valores por omisión: cuando la
> Municipalidad fija un plazo distinto, se cambia en el servidor, sin tocar el código y sin volver a instalar nada.
> Los tres últimos casos de la tabla no tienen plazo todavía: el mecanismo está listo, pero no borra nada hasta que la
> Municipalidad lo defina.

### 14. Anexo C — qué servicio corresponde a cada número

Los números están en el propio sitio público (`resources/views/sitio/preguntas-frecuentes.blade.php:38-64` y
`resources/views/sitio/portada.blade.php:42`). No hay que suponer nada:

| Número | Servicio | Dónde está escrito |
|---|---|---|
| **133** | Carabineros | `preguntas-frecuentes.blade.php:39-41` |
| **134** | **PDI** (Policía de Investigaciones) | `preguntas-frecuentes.blade.php:42-44` |
| **132** | **Bomberos** | `preguntas-frecuentes.blade.php:45-47`; `portada.blade.php:42` |
| 131 | Ambulancia (SAMU) | `preguntas-frecuentes.blade.php:48-50` |
| 1511 | Seguridad Municipal (teléfono configurable por la Municipalidad) | `preguntas-frecuentes.blade.php:51-64` + `app/Support/Publico/TelefonoDeEmergencia.php:32` (valor inicial 1511; se puede cambiar o dejar vacío desde el panel) |

**Texto final propuesto (Anexo C):** la tabla de arriba. Nota: el propio sitio marca esa página como «Borrador —
todavía no está validado por la Dirección de Seguridad Pública» (`preguntas-frecuentes.blade.php:20-27`), y mantiene
dos `[POR CONFIRMAR]` sobre el alcance de Seguridad Municipal y sobre qué denuncias conviene llevar a la PDI. Si el
manual va a ser el documento oficial, conviene que la Dirección valide esos dos puntos antes de publicar.

---

## Lo que depende de una decisión de César

1. **9.4 — el nombre de la persona encargada de Gestión de riesgo.** El sistema sólo tiene el rol; el nombre, el cargo
   y la unidad los designa la Municipalidad (Ley 21.364). Se propone dejar el texto con un hueco explícito en vez de
   inventarlo.
2. **6.5 — validación jurídica del texto de aviso al informante.** El texto existe y está citado; el propio código lo
   marca como pendiente de Jurídica/César (decisión P4 del spec 2026-11-30).
3. **7.6 — el modo laboratorio** necesita (a) que se publique la rama `feature/telefonia-modo-laboratorio` y (b) que
   César decida si se enciende en producción; además, si el manual quiere decir que la llamada de prueba aparece
   «marcada» en pantalla, hay que **implementar la marca visible** (hoy no existe en la interfaz).
4. **6/13.2 — los plazos de 180 días son defaults conservadores**, no políticas aprobadas. El código lo dice en cada
   sitio (`config/despacho.php`, `config/telefonia.php`). Si la Dirección fija otros plazos, se cambian por variable de
   entorno.
5. **Anexo C — la Dirección de Seguridad Pública** debería validar los dos `[POR CONFIRMAR]` que el propio sitio
   público todavía muestra (alcance de Seguridad Municipal y qué se deriva a la PDI).
6. **Aplicar en el código los textos legales (5.1).** Este trabajo no modificó nada: el pie, `marco.blade.php:170` y
   `Marco.tsx:253` siguen diciendo «según la Ley 21.719». Los textos exactos propuestos están en
   `seguridad-manual/textos-ley-5dic.md` §2.1, con la advertencia de revisar el pie a 390 px y en modo oscuro.
