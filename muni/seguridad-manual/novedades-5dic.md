# Novedades por versión — estado real al 5 de diciembre de 2026

> Archivo de trabajo para el manual de `seguridad-graneros`. No es el manual: es lo que hay que pegar en
> `manual-seguridad-graneros.md`. El manual no se editó.
>
> **Base de la verificación.** Se leyó el árbol `origin/develop` en `b398cc00` (la cabeza de PR #415, `develop` → `main`,
> abierta el 5-dic-2026), con `git show <sha>:<ruta>` y `git grep` sobre ese commit. Toda la columna «archivo:línea»
> de las tablas apunta a ese árbol.
>
> **Dato clave que cambia el manual:** lo que el manual llama «release 2» **ya está en producción**. El flujo
> «Imagen y despliegue» corrió en verde sobre `main` con la cabeza `b433ff78` el 4-dic-2026 a las 10:55 UTC
> (run del despliegue `47320409382`), y la app de terreno se publicó como `v1.3.12` ese mismo día
> (`terreno-graneros-1.3.12.apk`). La app **más reciente es la 1.3.12, no la 1.3.11**.
>
> **Lo que sí sigue fuera:** toda la telefonía 1511 (lo que el manual llama «release 3», «F5b» y «3b»). No hay
> ni una línea de ese código en `b398cc00`: vive en ramas que no son ancestro de `develop`.
>
> **Advertencia de nombres:** «release 2», «release 3», «F5b» y «3b» son nombres de trabajo internos. La dirección
> no los conoce y no se pueden usar en un manual oficial. El texto final de 3.6 nombra las versiones por **fecha**.

---

## Estado de lo marcado como pendiente

| Marca del manual (línea) | ¿En producción con este release? | Archivo:línea que lo prueba (árbol `b398cc00`) | Fecha del release |
|---|---|---|---|
| **«release 2» en general** (L13, L295) | **Sí** | Todo lo de la lista está en `b398cc00`; se desplegó con PR #407 → `main` `b433ff78`, run «Imagen y despliegue» en verde (4-dic 10:55 UTC) | 4-dic-2026 |
| Modal «Registrar incidente» en la sala (6.5, L573) | **Sí** | `app/Http/Controllers/Consola/OpcionesDeRegistroController.php:21`; `app/Data/Consola/Sala/OpcionesDeRegistroData.php:9`; `resources/js/consola/components/sala/BarraDeSala.registrar.test.tsx:46` | 4-dic-2026 (llegó a `main` en `7c78ff3a`, 30-nov) |
| Código de seguimiento de la denuncia, con enlace y QR (5.3, L403, L433) | **Sí** | `app/Support/Publico/CodigoDeConsulta.php:16` y `:20` (`LARGO = 12`); `app/Support/Publico/BuscadorDeAviso.php:81` | 4-dic-2026 (`c33ba6ba`, 30-nov) |
| Consultar por código (5.4, L452) | **Sí** | `app/Http/Controllers/ConsultaDeFolioController.php:143`; `resources/views/consulta/formulario.blade.php:18-23` (el formulario pide **solo** el código) | 4-dic-2026 (`c33ba6ba`, 30-nov) |
| Recuperar el código de una denuncia anterior (5.5, L464) | **Sí** | `app/Http/Controllers/CanjeDeCodigoController.php`; ruta en `routes/web.php:527` | 4-dic-2026 |
| Método fuerte para administradores (11.5, L969) | **Sí** | `app/Http/Middleware/ExigirMetodoFuerte.php:69`; `app/Listeners/SellarSesionesAlExigirMetodoFuerte.php:38`; `app/Filament/Pages/InterruptoresDelSistema.php` | 4-dic-2026 (`c5f6e2ae` y `f007dccc`, 30-nov) |
| Restablecer el segundo factor (11.2, L947) | **Sí** | `app/Filament/Resources/UserResource.php:900` y `:902` | 4-dic-2026 |
| Ingreso con la huella (4.3, L355) | **Sí**, pero el interruptor `ingreso-con-huella` **nace apagado** | `app/Support/Terreno/Huella/CredencialesDeHuella.php:30`; `app/Support/Interruptores/InterruptoresAdministrables.php:79`; `config/features.php:293` (`=> false`) | 4-dic-2026 (`56b334dd`, 25-nov) |
| Agrupar avisos del mismo hecho (9.4, L835) | **Sí** | `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:905` y `:967`; `:758` y `:785` (lote); `app/Data/Consola/Sala/AgrupacionDeMismoHechoData.php:10` | 4-dic-2026 |
| Rol Gestión de riesgo (9.4) | **Sí** | `app/Support/Roles.php:46` y `:58`; `app/Support/Despacho/AlcanceDeIncidentes.php:70` | 4-dic-2026 |
| App de terreno 1.3.11 (3.6, L295; 2.2 L141; 2.4 L199) | **Superada**: la vigente es la **1.3.12** (4-dic) | Release `v1.3.12` en GitHub con `terreno-graneros-1.3.12.apk` (4-dic 11:05 UTC); `android/app/build.gradle:8-9` y `:32-33` | 4-dic-2026 |
| Huella: «app 1.3.9» (L355) | **Desactualizado**: la huella con geocerca pide **app 1.3.10 o posterior** | `app/Support/Terreno/CapacidadDeLaApp.php:62` (`HuellaConGeocerca => '1.3.10'`) y `:50` | 4-dic-2026 |
| Teléfono de emergencia configurable (11.5, L969) | **Sí** | `app/Support/Publico/TelefonoDeEmergencia.php:32`; `app/Filament/Pages/InterruptoresDelSistema.php:295` | Ya estaba en `main` desde `9f3031ed` (18-nov); la corrección de las vistas públicas va en este release |
| Filtro por sector (panel) | **Sí** | `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:423` y `:425` | 4-dic-2026 (`81ca2a18`, 30-nov) |
| Nota de traspaso, «Mi turno» y muro (6.9) | **Sí** (ya en producción; el manual no lo marca) | `app/Http/Controllers/Consola/NovedadesController.php:51`; `app/Http/Controllers/Consola/MiTurnoController.php:38`; `app/Http/Controllers/Consola/VistaMuroController.php:35` | En `main` desde `1e9b08ef` (27-sep) |
| Geocerca precisa | **Sí** (interruptor `geocerca-de-terreno`, nace apagado) | `app/Support/Territorio/ConfiguracionDeGeocerca.php:17`; `app/Support/Interruptores/GuardasDeEncendido.php:37-38` | En `main` desde `b60894c7` (24-nov) |
| Posiciones nativas / rastro del móvil | **Sí** | `app/Support/Posiciones/Fuente/FuenteDeLaPosicion.php:21`; `app/Support/Posiciones/Fuente/DecisionDeFuente.php:13`; `app/Support/Posiciones/Fuente/SelectorDeFuente.php:8` | En `main` desde `d0086a13` (24-nov) |
| Sesión sellada (al encender el método fuerte) | **Sí** | `app/Listeners/SellarSesionesAlExigirMetodoFuerte.php:38` | 4-dic-2026 |
| Token de terreno cifrado en el Keystore | **Sí** | `android/app/src/main/java/cl/graneros/seguridad/terreno/TokenSeguro.java`; `.../CifradoConKeystore.java`; `docs/PENDIENTE.md:1316` | En `main` desde `133e7ed3` (28-nov) |
| Registro en vivo (avisos a la sala) | **Sí** | `app/Support/AvisoEnVivo.php:40` | Ya en `main` |
| Reintentos de cola | **Sí** | `app/Jobs/EnviarPushAlVecino.php:25` (`$tries = 3`) y `:32` (`backoff()`); `resources/app-terreno/reintentos.js`; `tests/Feature/ReintentosDeLaColaTest.php` | En `main` |
| Candados diarios y planificador | **Sí** | `routes/console.php:19-26` (`dailyAt('01:00')` + `withoutOverlapping(60)`); `routes/console.php:27-34` (`dailyAt('01:30')` + `withoutOverlapping(360)`) | En `main` |
| Reporte diario con reintento (10.2) | **Sí** | `app/Console/Commands/ReintentarReporteDiarioJefatura.php:26`; `routes/console.php:470` y `:476` | En `main` desde `25aa2f75` (27-nov) |
| MFA de tres métodos (4.3) | **Sí** | `config/muni-mfa.php:46` (`'metodos_permitidos' => ['passkey', 'totp', 'email', 'recuperacion']`) | Ya en `main` |
| **«release 3»** — Telefonía 1511 en la sala: franja «Sonando», lista «Llamadas del 1511», «Registrar desde esta llamada» (7.1–7.4, L64, L659) | **NO — sigue fuera** | No existe en `b398cc00`: `git grep -iE "BarraLlamadaEntrante|Llamadas del 1511|Registrar desde esta llamada"` sobre `b398cc00` no devuelve nada. La rama `release3/telefonia-app` (`6c1d5982`, 1-dic) **no** es ancestro de `origin/develop` | Pendiente |
| **«F5b»** — Transcripción en vivo de la llamada (7.5, L711) | **NO — sigue fuera** | No existe en `b398cc00`: `git grep -iE "transcribir_llamadas"` sólo encuentra el `.env.example:847` (la variable de un trabajo de transcripción **de audio de terreno**, no de llamadas). La rama `feature/telefonia-1511-sala-transcripcion` (`9f6bf65f`, 1-dic) **no** es ancestro de `origin/develop` | Pendiente |
| **«3b»** — Modo laboratorio de telefonía (7.6, L719) | **NO — sigue fuera** | No existe en `b398cc00`: `git grep -iE "laboratorio"` sobre `b398cc00` no devuelve nada del sistema. La rama `feature/telefonia-modo-laboratorio` (`b4a4694d`, 1-dic) **no** es ancestro de `origin/develop` | Pendiente |
| **PR #396** — minimización de la evidencia de cédula presencial | **Sí — entra con este release** | `app/Privacidad/MinimizadorDeEvidenciaDeCedula.php`; `app/Privacidad/VerificacionPresencialCedula.php`; `app/Console/Commands/ComprobarEvidenciaDeCedula.php`; `database/migrations/2026_11_30_120000_minimizar_evidencia_de_cedula_presencial.php` | 5-dic-2026 (PR #396 fusionado a `develop` el 5-dic 01:00, `b398cc00`) |
| «En la sala este botón aparece deshabilitado («próximamente»)» (9.3, L831) | **El botón no existe en la sala** | `git grep -iE "Pedir ubicaci"` sobre `resources/js/consola/**` y `app/Http/Controllers/Consola/**` no devuelve nada. Solo existe en el panel: `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:1364` (etiqueta «Pedir ubicación») | No aplica: la frase describe algo que no está |

---

## Sección 3.6 Novedades por versión — texto final

Markdown listo para pegar en `manual-seguridad-graneros.md` (reemplaza el bloque de la L291 a la L298).

```markdown
### 3.6 Novedades por versión

Las versiones se nombran por el día en que se publicaron. La app del terreno lleva su propio número de versión: la
última es la **1.3.12**, del 4 de diciembre de 2026. El resto del sistema se actualiza solo, sin que nadie tenga que
hacer nada.

| Versión | Qué suma |
|---|---|
| 5 de diciembre de 2026 | La acreditación presencial de cédula deja de guardar un número que se podía reconstruir. |
| 4 de diciembre de 2026 (app de terreno 1.3.12) | El código de seguimiento de la denuncia, con su enlace y su QR; el modal «Registrar incidente» en la sala; el método fuerte para administradores; el restablecimiento del segundo factor; el ingreso con la huella; la agrupación de avisos del mismo hecho; el rol Gestión de riesgo; la app de terreno 1.3.12. |
| Todavía no está | La telefonía 1511 en la sala (franja «Sonando», lista «Llamadas del 1511» y «Registrar desde esta llamada»), la transcripción en vivo de la llamada y el modo laboratorio de telefonía. Se cuentan en la sección 7. |

**5 de diciembre de 2026**

- **Qué se agregó.** En la acreditación presencial de cédula (panel, «Solicitudes ARCOP») el sistema dejó de guardar
  el número de cédula del vecino en una forma que se podía volver a obtener. Ahora comprueba que el número coincide
  con el documento registrado y guarda solo quién acreditó y que coincidió.
- **Quién lo usa.** El administrador y el supervisor que resuelven solicitudes ARCOP, y quien revise la auditoría.
- **Qué cambia para él.** En pantalla nada: el resultado es el mismo. Lo que cambia es que la cédula del vecino no
  queda guardada en una forma reconstruible.

**4 de diciembre de 2026 (app de terreno 1.3.12)**

- **Qué se agregó.**
  - El vecino recibe, junto al folio, un **código de seguimiento** de 12 caracteres, un enlace y un QR. Con ese código
    consulta su aviso sin escribir su RUT, y puede recuperar el código de una denuncia anterior.
  - En la sala aparece el botón rojo **«Registrar»**, que abre el modal **«Registrar incidente»** (ver 6.5).
  - El administrador puede **restablecer el segundo factor** de otra cuenta (ver 11.2).
  - El **método fuerte para administradores** (ver 11.5): al encenderlo, cada administrador vuelve a ingresar y sus
    sesiones abiertas se cierran.
  - La **agrupación de avisos del mismo hecho** (ver 9.4).
  - El **rol Gestión de riesgo** (ver 9.4).
  - La **app de terreno 1.3.12**, con la guía «Inicio automático» para los teléfonos Xiaomi, Samsung, OPPO, realme,
    OnePlus, Huawei y Honor (ver 2.4) y con el acceso con la huella (ver 4.3).
- **Quién lo usa.**
  - El vecino: el código de seguimiento y la consulta del aviso.
  - El operador y el supervisor de la sala: el modal «Registrar incidente» y la agrupación de avisos.
  - El administrador: el restablecimiento del segundo factor, el método fuerte y el rol Gestión de riesgo.
  - El patrullero: la app 1.3.12, la huella y la guía «Inicio automático».
- **Qué cambia para él.**
  - El vecino ya no necesita su RUT para volver a ver su aviso, y su código no queda pegado a su cédula.
  - La operadora ya no tiene que salir de la sala para anotar un aviso que llega por teléfono, radio, WhatsApp o mesón.
  - El administrador puede recuperar el acceso de un funcionario sin pedirle la contraseña.
  - El patrullero puede entrar con la huella y dejar de perder el turno cuando el sistema del teléfono lo manda a
    segundo plano.
```

**Nota para quien pegue el bloque:** el texto está verificado contra `b398cc00`. Revisa solo las negritas y el
subrayado al pegar, que en Markdown cambian el aspecto.

**Convención que hay que cambiar además (L13):** el manual ya no puede explicar «release 2» y «release 3», porque la
dirección no conoce esos nombres. Texto propuesto para la L13:

```markdown
- Las funciones que se publicaron después de la primera versión dicen la fecha en que llegaron. La única sección con
  funciones que todavía no están instaladas es la 7 (Telefonía 1511).
```

---

## Marcas «próximamente» y marcas de versión que hay que quitar

Lista literal de las cadenas a reemplazar, con el motivo. Todas las cadenas están en
`/home/cesar/Dev/reports/muni/seguridad-manual/manual-seguridad-graneros.md`.

### 3.1 La única marca «próximamente» del manual

| Línea | Cadena literal a reemplazar | Por qué y por qué se reemplaza |
|---|---|---|
| 831 | `En la sala este botón aparece deshabilitado («próximamente»).` | La frase describe algo que no existe: en `b398cc00` no hay ningún botón «Pedir ubicación» en la sala (`git grep -iE "Pedir ubicaci"` sobre `resources/js/consola/**` y `app/Http/Controllers/Consola/**` no devuelve nada). Solo existe en el panel (`app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:1364`). No se puede decir «deshabilitado» de algo que no está. Reemplazar por: `Hoy este botón está solo en el panel; en la sala todavía no existe.` |

### 3.2 Marcas de versión («release 2») que ya son verdad y sobran

Todas estas marcas se pueden quitar **enteras** (la función ya está en producción desde el 4-dic-2026). Va el
texto exacto y el reemplazo.

| Línea | Cadena literal a reemplazar | Reemplazo propuesto |
|---|---|---|
| 13 | `- **Disponible desde el release 2** y **Disponible desde el release 3** indican que la función se publica con esa versión del sistema. Si todavía no la ves, tu sistema aún no tiene esa versión.` | `- Las funciones que se publicaron después de la primera versión dicen la fecha en que llegaron. La única sección con funciones que todavía no están instaladas es la 7 (Telefonía 1511).` |
| 64 | `Franja de llamada entrante y lista de llamadas en la sala. Disponible desde el release 3.` | `Franja de llamada entrante y lista de llamadas en la sala. Todavía no está instalada: se publica con la próxima versión de la sala.` |
| 141 | `> Disponible desde el release 2: la página `/instalar` y la app versión 1.3.11. [POR CONFIRMAR: que la guía de instalación vigente coincida con estos pasos.]` | `> La app versión 1.3.12 (4 de diciembre de 2026). La página `/instalar` es del sistema de dispositivos, que no es este sistema: [POR CONFIRMAR con Informática que la guía de instalación vigente coincida con estos pasos.]` |
| 199 | `> Disponible desde el release 2: la guía de «Inicio automático» (app 1.3.11).` | `> La guía de «Inicio automático» viene con la app 1.3.12.` |
| 298 | `> [POR CONFIRMAR: qué significan exactamente «release 2» y «release 3» para la dirección, y el alcance de «F5b» y «3b»; el manual asume release 2 = lo que está en la rama de desarrollo y aún no en producción.]` | Se borra la línea entera: se reemplaza por el bloque nuevo de 3.6. |
| 355 | `(Disponible desde el release 2; app 1.3.9; interruptor `ingreso-con-huella`)` | `(app 1.3.10 o posterior; interruptor `ingreso-con-huella`, que enciende el administrador)` |
| 403 | ` (Disponible desde el release 2: la confirmación suma el código de seguimiento, su enlace y un QR.)` | ` La confirmación además suma el código de seguimiento, su enlace y un QR.` |
| 433 | `3. Disponible desde el release 2: copia el código de seguimiento de 12 caracteres (con la forma `ABCD-EFGH-JKMN`) o escanea el QR.` | `3. Copia el código de seguimiento de 12 caracteres (con la forma `ABCD-EFGH-JKMN`) o escanea el QR.` |
| 452 | `**Con el código de seguimiento** (Disponible desde el release 2; reemplaza a la anterior).` | `**Con el código de seguimiento** (es la forma vigente; reemplaza a la anterior).` |
| 464 | `Disponible desde el release 2.` | Se borra la línea (el párrafo queda igual). |
| 481 | `Desde el release 2 el enlace del correo lleva el código de seguimiento.` | `El enlace del correo lleva el código de seguimiento.` |
| 573 | `> **Disponible desde el release 2.**` | Se borra la línea y el espacio que deja (el bloque de 6.5 empieza con «**Qué es.**»). |
| 821 | `Desde el release 2 es preferible el modal de la sala (6.5).` | `Es preferible el modal de la sala (6.5).` |
| 835 | `> Disponible desde el release 2.` | Se borra la línea (la sección 9.4 empieza con «**Agrupar.**»). |
| 947 | `Disponible desde el release 2. «Usuarios», «Restablecer segundo factor»,` | `«Usuarios», «Restablecer segundo factor»,` |
| 969 | `Disponible desde el release 2: el «Método fuerte para administradores»;` | `El «Método fuerte para administradores»;` |
| 1036 | ` (código y QR desde el release 2)` | (borrar el paréntesis) |
| 1053 | ` | Código de seguimiento | 12 letras y números que permiten consultar el aviso (release 2). |` | ` | Código de seguimiento | 12 letras y números que permiten consultar el aviso. |` |

### 3.3 La tabla de 3.6 que se reemplaza entera

| Línea | Cadena literal a reemplazar |
|---|---|
| 295–296 | `| Release 2 | Código de seguimiento de la denuncia (con enlace y QR); modal «Registrar incidente» en la sala; método fuerte para administradores; restablecer el segundo factor; ingreso con huella; agrupar avisos; rol Gestión de riesgo; app de terreno 1.3.11. |` y `| Release 3 | Telefonía 1511 en la sala: franja de llamada entrante, lista «Llamadas del 1511» y «Registrar desde esta llamada». |` |

Se reemplazan por la tabla nueva del bloque 3.6 de este archivo.

### 3.4 Corrección de contenido que NO es una marca de versión (importante)

| Línea | Qué está mal hoy | Por qué | Texto propuesto |
|---|---|---|---|
| 443 | `**Con folio y RUT (versión vigente en producción).**` | Ya no es la versión vigente. Desde el release del 4-dic, `/consultar` pide **solo** el código de seguimiento y **ignora** folio y RUT (`app/Http/Controllers/ConsultaDeFolioController.php:143`; `resources/views/consulta/formulario.blade.php:18-23`; CHANGELOG «Sin publicar → Cambiado»). Lo único que sigue con folio y RUT es el canje de códigos de denuncias anteriores (5.5). | `**Con folio y RUT (la forma anterior; el formulario ya no la pide).**` y, en el punto 2, cambiar `Escribe «Folio» y «Tu RUT» y toca «Consultar».` por `Escribe el «Código de seguimiento» y toca «Consultar».` — o, mejor, borrar el bloque 443–450 y dejar solo la forma vigente, que es la que describe 5.3–5.5. |
| 711 | `> **Función no habilitada.** La transcripción en vivo está apagada en producción. Mientras no esté validada por Asesoría Jurídica no se usa, y este manual no describe pasos para ella.` | Dice «está apagada en producción», pero la transcripción de llamadas **no está publicada**: no hay código en `b398cc00` y la rama `feature/telefonia-1511-sala-transcripcion` no es ancestro de `develop`. No es un interruptor apagado: es una función que todavía no existe en la sala. | `> **Todavía no está publicada.** La transcripción en vivo de la llamada no viene con la versión de hoy. Mientras no esté validada por Asesoría Jurídica no se usa, y este manual no describe pasos para ella.` |
| 719 | `> [POR CONFIRMAR: disponibilidad de esta función (se rotuló «3b»), cómo se enciende y qué texto exacto muestra en pantalla; el catálogo no lo detalla.]` | El rótulo interno «3b» no puede quedar en un manual oficial. Además, el modo laboratorio **no está en producción** (rama `feature/telefonia-modo-laboratorio`, `b4a4694d`, fuera de `develop`), así que la sección 7.6 debe avisarlo y no describirlo como si existiera. | `> **Todavía no está publicada.** El modo laboratorio de telefonía viene con la próxima versión de la sala. Cuando se publique, esta sección explicará cómo se enciende y qué texto exacto muestra en pantalla.` |
| 7.6 completa (L713–719) | Describe el modo laboratorio como si existiera en pantalla. | No hay código de modo laboratorio en `b398cc00`. | Conviene encabezarla con `> **Sección de una función que todavía no está publicada.**` antes de la descripción, para que nadie la tome por un paso que se pueda hacer hoy. |

### 3.5 Lo que NO hay que tocar (sigue siendo verdad)

- **L659** (`> **Disponible desde el release 3.** Si tu sala no muestra la franja «Sonando» ni la columna «Llamadas del 1511», esta versión aún no está instalada. …`): la telefonía 1511 sigue sin publicarse. Solo conviene quitarle el nombre interno «release 3» y escribir «la próxima versión de la sala».
- **L64** (fila «Telefonía 1511» de la matriz de roles): el contenido es correcto; solo cambia la marca de versión (ver 3.2).
- **L94** (`[POR CONFIRMAR: estado de `pwa-del-vecino` y `denuncia-en-react` en producción]`): en `b398cc00` los dos interruptores siguen **apagados por omisión** (`config/features.php:49` y `config/features.php:116`), así que la duda sigue abierta y depende del estado real en el panel, no del código.
- **L610** (`El texto de aviso al informante es provisional. [POR CONFIRMAR: texto definitivo…]`): el CHANGELOG de `b398cc00` sigue diciendo «Pendiente: el texto del aviso al informante es provisional, a la espera de validación jurídica». Sigue vigente.

---

## Cómo se comprobó

- `git fetch origin --prune` y lectura del árbol con `git show origin/develop:<ruta>` / `git grep … origin/develop`.
- `b398cc00` = `origin/develop` después del merge de PR #396 (5-dic-2026 01:00:57 -0300) y = `headRefOid` de PR #415 (`develop` → `main`, estado OPEN).
- Ramas de la telefonía comprobadas con `git merge-base --is-ancestor <rama> origin/develop`: `release3/telefonia-app` (`6c1d5982`), `feature/telefonia-1511-sala-transcripcion` (`9f6bf65f`) y `feature/telefonia-modo-laboratorio` (`b4a4694d`) **no** son ancestro de `develop`.
- Historial de despliegue: `gh run list -R Graneros-Municipalidad/seguridad-graneros --branch main` → «Imagen y despliegue» en verde sobre `b433ff78` el 4-dic-2026 10:55 UTC.
- App de terreno: `gh release list` → `v1.3.12` (4-dic-2026 11:00 UTC) con `terreno-graneros-1.3.12.apk`; `v1.3.11` (29-nov-2026) es anterior.
- Estado de los PR: `gh pr view 396` → MERGED (2026-12-05T04:00:57Z, base `develop`); `gh pr view 415` → OPEN, base `main`, head `develop` @ `b398cc00`.
- Ojo con la cuenta: el repo real es `Graneros-Municipalidad/seguridad-graneros`. La ruta `muni-graneros/seguridad-graneros` devuelve un espejo desactualizado (PR #396 aparece ahí como abierto).
