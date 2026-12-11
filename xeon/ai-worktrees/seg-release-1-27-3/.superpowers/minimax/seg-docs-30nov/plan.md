# seg-docs-30nov — los documentos dicen lo que hay al 30 de noviembre

Rama `docs/estado-al-30-nov` @ `c6dbb691` (ya contenida en `origin/develop` = `20a1b68d`: el PR #388 se fusionó el 30-nov). Sin push (lo hace el arquitecto). Solo documentación: `docs/PENDIENTE.md`, `docs/DESPLIEGUE.md` (dos notas) y `README.md`.

## Diagnóstico

- `docs/PENDIENTE.md:3-19` tiene su último corte el 1-oct y `docs/PENDIENTE.md:21-25` todavía dice que el sistema «no está publicado en internet». Está publicado: `https://seguridad.municipalidadgraneros.cl` responde 200 en `/`, `/login` y `/admin/login`, y 204 en `/up` (verificado 2026-11-30). `README.md:59-60` dice lo mismo («no está expuesto a internet»).
- Ítems que el archivo da por abiertos y tienen evidencia de cierre:

| Líneas | Ítem | Evidencia |
|---|---|---|
| 36, 58-60, 62 | Publicar el sistema | Respuestas del dominio, verificado 2026-11-30 |
| 37 | Credenciales de Graph | Mailer `graph` con todas sus claves definidas (verificado 2026-11-30). El envío real: sin verificar |
| 39, 337-350, 470 | Keystore de firma y release firmada | Respaldo cifrado en `secretos-graneros` #44 (según dev-ec); releases `v1.3.10` y `v1.3.11` en GitHub (verificado) |
| 81-83, 286-292 | Clave real de los respaldos | `backup.backup.password` definida (verificado). La copia fuera del servidor: sin verificar, sigue abierta |
| 114-115 | «El APK firmado es lo que falta» | Release `v1.3.11`, PR #380 y #381 |
| 141-145, 877-879 | `activitylog:clean` no borra en producción | `24b09cc2` (2026-10-02): `routes/console.php:155` y `:266` lo agendan con `--force` |
| 494-508, 749-750 | Environment `apk-firmado` | Existe y solo admite etiquetas `v*` (API de GitHub, verificado). **Sin revisores obligatorios: sigue abierto** |
| 510-520 | Host de producción de la app | `tools/fijar-servidor-terreno.mjs:33` y el dominio que responde |
| 610-625, 755 | Lápida de `sw.js` y `/terreno` en 404 | `/sw.js` 200 con `registration.unregister` y `/terreno` 404 en producción (verificado). La fecha de la lápida: sin verificar |
| 675-676, 722-723 | El servidor no rechaza un APK viejo | `e5274009` (2026-10-01): `app/Http/Middleware/ExigirVersionMinimaDeTerreno.php` responde 426. El valor de `TERRENO_VERSION_MINIMA` en producción: sin verificar |
| 873-874, 923 | Partes 1 y 2 del spec de la sala | El propio archivo las da por hechas en `:863-866` y `:909-913`; `routes/consola.php:118` y `resources/js/consola/sala/contingencia.test.ts` |
| 1218 | `demo:turno` duplica el pánico | `56f36b1a` (2026-10-29): `SimuladorDeTurno.php:341` usa `RegistroDePanico`. La prueba con Reverb real sigue abierta |
| 1456-1457 | El vecino no cifra el historial | `5fccf865` (2026-09-30): `HandleInertiaRequestsVecino.php:69` |

- Contradicciones con producción, que se anotan sin tachar nada: `docs/PENDIENTE.md:757` y `docs/DESPLIEGUE.md:3012` dicen que la grabación de audio está APAGADA, y `docs/PENDIENTE.md:1506` que la huella está APAGADA. En la tabla `features` de producción los dos interruptores figuran encendidos (verificado 2026-11-30). Lo de la grabación queda como **decisión pendiente de César**; el documento no afirma si es lícito.
- `docs/PENDIENTE.md:236` dice «segundo factor por correo»; `config/muni-mfa.php:46` permite llave de acceso, aplicación autenticadora, correo y recuperación.
- No existe una tabla del estado de los interruptores. Va en `docs/PENDIENTE.md` y no en `docs/DESPLIEGUE.md`: `docs/DESPLIEGUE.md:2837` explica *cómo* se enciende un interruptor y no lleva estado; una foto con fecha y con un pendiente de César es materia del registro fechado. `DESPLIEGUE.md` solo recibe dos notas que apuntan a ella.
- `tests/Feature/DocumentacionAlDiaTest.php` **no ata nombres de interruptores ni la estructura de los documentos**: cubre `.env.example`, la cantidad de pruebas del README (`:291-311`) y la versión de PHP. La tabla trae los 29 interruptores de `config/features.php`: 15 encendidos, 11 apagados y 3 sin fila informada (`eventos-de-camaras`, `modo-demostracion`, `texto-legal-del-correo`), marcados «sin verificar».
- Otros candados que leen estos documentos y que las ediciones respetan: `tests/Feature/OrdenDeDespliegueDeLaFase3Test.php` corta `PENDIENTE.md` en la **primera** aparición de `## Fase 3` (ningún texto nuevo la contiene antes de la sección real), exige `es_mixto` antes de «instalar el firmado en TODAS las patrullas» (no se tocan) y prohíbe `curl` con `Bearer` en la misma línea (ningún texto nuevo lleva `curl`). Las dos ediciones de `DESPLIEGUE.md` solo insertan.
- `README.md:54` declara `7049+ pruebas` y la suite tiene 7049 declaraciones al 30-nov sobre `c6dbb691`: hoy no hay que cambiarlo. La Tarea 2 lo vuelve a contar por si la rama se actualiza.
- **R9**: el PR #383 está fusionado a `main` (`b0839715`). El run de despliegue 46345548181 tenía la imagen publicada y el job «Instalar en el VPS municipal» **en curso** a las 05:02 UTC del 30-nov. El texto del corte depende de cómo termine: lo resuelve la Tarea 1, paso 1.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es un cambio de documentación.

## Tarea 1 — Aplicar las ediciones de los tres documentos

Todas las ediciones están en el script de abajo como pares (texto actual, texto nuevo). El script exige que cada texto actual aparezca exactamente una vez y, si alguno falla, no escribe nada. **No se edita a mano ni se cambia ningún texto del script.**

1. Estado del despliegue de R9 (solo lectura):

   ```bash
   R9="$(GH_TOKEN="$(gh auth token --user muni-graneros)" gh run view 46345548181 -R muni-graneros/seguridad-graneros --json conclusion --jq '.conclusion')"
   echo "R9=${R9:-sin-concluir}"
   ```

   Si imprime `R9=success`, el segundo argumento del script es `success`. Con cualquier otro valor (vacío, `failure`, `cancelled`) es `sin-verificar`.

2. Extraer el script del plan y ejecutarlo desde la raíz del worktree:

   ```bash
   awk '/^```python$/{f=1;next} /^```$/{f=0} f' .superpowers/minimax/seg-docs-30nov/plan.md > /tmp/seg-docs-30nov-aplicar.py
   python3 /tmp/seg-docs-30nov-aplicar.py . success        # o: sin-verificar, según el paso 1
   ```

   Salida esperada: tres líneas `escrito …`. Si imprime `NO SE ESCRIBIÓ NADA`, se detiene la tarea y se reporta la lista tal cual (no se ajusta el script).

3. Nada más cambia. `git status --short` debe listar solo `docs/PENDIENTE.md`, `docs/DESPLIEGUE.md` y `README.md`.

Qué hace el script, para quien revise:

| Archivo | Edición | Qué cambia |
|---|---|---|
| `docs/PENDIENTE.md:3` | 1 | Inserta el «Corte al 2026-11-30» encima del corte del 1-oct, que pasa a «(corte anterior)» |
| `:23-25` | 2 | Tacha «no está publicado en internet» — RESUELTO |
| `:29` | 3 | Inserta la sección «Interruptores en producción (30-nov)» con su «Pendiente» antes de la sección 1 |
| `:36`, `:37`, `:39` | 4, 5, 6 | Publicar, Graph y keystore — RESUELTO (Graph: el envío, sin verificar) |
| `:58`, `:62`, `:83` | 7, 8, 9 | Notas fechadas: ya publicado; clave de respaldos definida, copia externa sin verificar |
| `:114-115` | 10 | «El APK firmado es lo que falta» — RESUELTO |
| `:141` | 11 | `activitylog:clean` — RESUELTO en `24b09cc2` |
| `:236` | 12 | Segundo factor: tres métodos |
| `:286`, `:337` | 13, 14 | Clave real de respaldos y firma de release — RESUELTO |
| `:470`, `:494`, `:510`, `:610` | 15, 16, 17, 18 | a) y a.2) RESUELTO; a.1) existe y limita a `v*`, sin revisores; e) lápida publicada |
| `:675`, `:722` | 19, 20 | Rechazo del APK viejo — RESUELTO en `e5274009` |
| `:749-755` | 21, 22, 23 | Puerta de despliegue: nota en el environment (sigue sin marcar), release y `/terreno` 404 marcadas |
| `:757`, `:977` | 24, 25 | Grabación: figura encendida, decide César |
| `:873`, `:877`, `:923` | 26, 27, 28 | Partes 1 y 2 de la sala — RESUELTO; nota de la purga |
| `:1155`, `:1218`, `:1456-1457`, `:1506` | 29, 30, 31, 32 | Nota en la Fase 4.7; duplicación del pánico y `encryptHistory` — RESUELTO; huella encendida |
| `README.md:59-60` | 1 | «No está expuesto a internet» pasa a «está publicado en …» |
| `docs/DESPLIEGUE.md:136`, `:3012` | 1, 2 | Dos notas fechadas, solo inserción |

```python
#!/usr/bin/env python3
"""Aplica las ediciones del plan seg-docs-30nov. Uso: aplicar.py <raiz-del-worktree> <success|otro>

Cada edición es (texto actual, texto nuevo). El texto actual debe aparecer EXACTAMENTE una vez;
si no, el script termina sin escribir nada. No decide nada: sólo reemplaza.
"""
import pathlib
import sys

raiz = pathlib.Path(sys.argv[1])
r9_instalado = sys.argv[2] == "success"

URL = "https://seguridad.municipalidadgraneros.cl"

if r9_instalado:
    R9 = (
        "R9 (#383, `b0839715`: restablecimiento del segundo factor con el aviso `SegundoFactorRestablecido`, y\n"
        ">   `queue-prefork` instalado y **apagado**; encenderlo lo decide César) está en producción desde el 2026-11-30\n"
        ">   (run de despliegue 46345548181, conclusión `success`, verificado 2026-11-30)."
    )
else:
    R9 = (
        "R9 (#383, `b0839715`: restablecimiento del segundo factor con el aviso `SegundoFactorRestablecido`, y\n"
        ">   `queue-prefork` instalado y **apagado**; encenderlo lo decide César) está fusionado a `main`; su instalación\n"
        ">   (run de despliegue 46345548181) queda **sin verificar**: el run no había concluido al escribir este corte."
    )

CORTE = f"""> **Corte al 2026-11-30 (léelo primero).** El sistema **está publicado**: `{URL}` responde 200 en `/`,
> `/login` y `/admin/login`, y 204 en `/up` (verificado 2026-11-30). Las secciones de abajo conservan su fecha; lo
> cerrado desde el 1-oct quedó marcado en su sitio con «RESUELTO» y la fecha 2026-11-30, y lo que no se pudo comprobar
> dice «sin verificar».
>
> - **Fusionado a `main`** (cada merge dispara el despliegue): R6 (#373), R7 (#377), R8a (#379) y la APK de terreno
>   1.3.11 (#381; release `v1.3.11` publicada el 2026-11-29, con el token de terreno cifrado en el Keystore,
>   `a4e37d7e`, PR #380). {R9}
> - **Definido en la configuración del servidor (verificado 2026-11-30), sin probar el efecto:** correo por `graph`
>   con todas sus claves (que el correo llegue: **sin verificar**); `backup.backup.password` (la copia de la clave
>   fuera del servidor: **sin verificar**); `INDICE_RUT_CLAVE` cargada y el índice de RUT al día (2/2, según dev-ec);
>   Redis con contraseña (sin ella responde `NOAUTH`, comprobado el 30-nov por dev-ec).
> - **APK:** el keystore de firma existe y su respaldo cifrado está en `secretos-graneros` #44 (según dev-ec). El
>   environment `apk-firmado` sólo firma desde etiquetas `v*` (verificado 2026-11-30 con la API de GitHub) y **sigue
>   sin revisores obligatorios**.
> - **Interruptores:** tabla en «Interruptores en producción (30-nov)», más abajo. `exigir-telefono-identificado`
>   está encendido desde el 2026-11-28 11:07. `grabacion-de-terreno` figura encendido: **decisión pendiente de César**.
> - **Carriles abiertos al 30-nov:** #382 (tiempo límite de Pest en el Xeon), #385 (dependencias menores) y #387
>   (filtro por sector en Incidentes). En construcción, sin PR todavía: Filament 5.12, precisión de la geocerca y
>   sellado de sesiones.
> - **Lo que sigue abierto para César, la Dirección y Jurídica:** `~/Dev/reports/muni/seguridad-pendientes-20261130.md`.

"""

INTERRUPTORES = """## Interruptores en producción (30-nov)

Foto de la tabla `features` de producción al 2026-11-30 (verificado 2026-11-30; una fila global por interruptor). Es
una foto con fecha, no la fuente: el valor vigente se mira en el panel («Interruptores del sistema») o con
`php artisan feature`, y cómo encender cada uno está en `docs/DESPLIEGUE.md`. La última columna es el valor de
`config/features.php`, que sólo rige cuando no hay fila.

| Interruptor | Producción (30-nov) | `config/features.php` |
|---|---|---|
| `aviso-por-proximidad` | **Encendido** | apagado |
| `boton-de-emergencia` | **Encendido** | encendido |
| `escalar-por-prioridad` | **Encendido** | apagado |
| `exigir-telefono-identificado` | **Encendido** (desde el 2026-11-28 11:07) | apagado |
| `geocerca-de-terreno` | **Encendido** | apagado |
| `grabacion-de-terreno` | **Encendido** — ver «Pendiente» | apagado |
| `iconos-de-vehiculos` | **Encendido** | apagado |
| `incidentes-en-tiempo-real` | **Encendido** | apagado |
| `ingreso-con-huella` | **Encendido** | apagado |
| `medicion-de-terreno` | **Encendido** | apagado |
| `metodo-fuerte-para-administradores` | **Encendido** | apagado |
| `rastro-nativo-captura` | **Encendido** | apagado |
| `rastro-nativo-de-terreno` | **Encendido** | apagado |
| `segundo-factor-de-terreno` | **Encendido** | apagado |
| `un-reportero-por-turno` | **Encendido** | apagado |
| `cierre-por-inactividad` | Apagado | apagado |
| `consola-react` | Apagado | apagado |
| `denuncia-en-react` | Apagado | apagado |
| `difuminado-de-caras` | Apagado | apagado |
| `dotacion-en-el-mapa` | Apagado | apagado |
| `mapas-del-panel` | Apagado | apagado |
| `patente-por-foto` | Apagado | apagado |
| `pwa-del-vecino` | Apagado | apagado |
| `sugerencia-de-mismo-hecho` | Apagado | apagado |
| `tablero-de-gestion-ampliado` | Apagado | apagado |
| `version-nueva-en-pantallas` | Apagado | apagado |
| `eventos-de-camaras` | Sin fila informada: regiría el archivo (**sin verificar**) | apagado |
| `modo-demostracion` | Sin fila informada: regiría el archivo (**sin verificar**) | apagado |
| `texto-legal-del-correo` | Sin fila informada: regiría el archivo (**sin verificar**) | apagado |

**Pendiente:**

- **`grabacion-de-terreno` figura encendido y este documento no registra cerradas sus puertas** (respuesta de
  Asesoría Jurídica sobre la Ley 21.802, acto administrativo, EIPD y WER medido en teléfono real; ver «Grabación de
  audio de terreno», más abajo, y `docs/DESPLIEGUE.md`). **Decide César:** confirmar por escrito que las puertas están
  cumplidas o apagarlo. Este documento no afirma que sea lícito ni que no lo sea.
- `exigir-telefono-identificado`: el único teléfono sin identificar se usó por última vez antes del encendido y
  queda bloqueado (verificado 2026-11-30).
- `ingreso-con-huella`, `aviso-por-proximidad`, `geocerca-de-terreno` y los dos del rastro nativo están encendidos;
  las pruebas en teléfono real que este documento pide para cada uno no constan hechas acá (**sin verificar**).
- `queue-prefork` no es un interruptor de esta tabla: se enciende con `QUEUE_PREFORK=true` en el entorno, está
  instalado y apagado, y encenderlo lo decide César (`docs/DESPLIEGUE.md`, «Workers preforkeados»).

"""

PENDIENTE = [
    # 1. Corte nuevo arriba del anterior.
    (
        "> **Corte al 2026-10-01 (léelo primero).** Este archivo",
        CORTE + "> **Corte al 2026-10-01 (corte anterior).** Este archivo",
    ),
    # 2. «No está publicado».
    (
        "propia isla, pero **no está publicado en internet**: se llega por VPN y túnel\nSSH. Cómo entrar",
        "propia isla, ~~pero **no está publicado en internet**: se llega por VPN y túnel\nSSH~~ — **RESUELTO**: "
        f"publicado en `{URL}` (verificado 2026-11-30). Cómo entrar",
    ),
    # 3. Tabla de interruptores.
    (
        "## 1. Lo que falta para que la Muni pueda usarlo de verdad\n",
        INTERRUPTORES + "## 1. Lo que falta para que la Muni pueda usarlo de verdad\n",
    ),
    # 4. Publicarlo.
    (
        "| **Publicarlo**: bloque en el Caddyfile + registro DNS en Cloudflare |",
        "| ~~**Publicarlo**: bloque en el Caddyfile + registro DNS en Cloudflare~~ — **RESUELTO**: "
        f"`{URL}` responde 200 en `/`, `/login` y `/admin/login`, y 204 en `/up` (verificado 2026-11-30) |",
    ),
    # 5. Graph.
    (
        "| **Credenciales de Microsoft Graph** en el `.env` — el código",
        "| ~~**Credenciales de Microsoft Graph** en el `.env`~~ — **RESUELTO** en la configuración: el mailer por "
        "omisión es `graph` y sus claves (tenant, cliente, secreto, remitente y vencimiento) están definidas "
        "(verificado 2026-11-30); que el correo **llegue** sigue **sin verificar**. Texto original: el código",
    ),
    # 6. Keystore.
    (
        "| **Keystore de firma del APK** | La Muni |",
        "| ~~**Keystore de firma del APK**~~ — **RESUELTO**: existe y su respaldo cifrado está en "
        "`secretos-graneros` #44 (según dev-ec; sin verificar por esta vía). Releases firmadas `v1.3.10` y `v1.3.11` "
        "publicadas (verificado 2026-11-30 en GitHub) | La Muni |",
    ),
    # 7. «Mientras no se publique».
    (
        "**Mientras no se publique, la app de terreno no sirve**",
        "*(2026-11-30: ya está publicado, ver el corte de arriba; el párrafo queda como registro.)* "
        "**Mientras no se publique, la app de terreno no sirve**",
    ),
    # 8. Lista del día de publicar.
    (
        "### Lo que hay que cambiar el día que se publique (junto, no por partes)\n",
        "### Lo que hay que cambiar el día que se publique (junto, no por partes)\n\n"
        "> **2026-11-30:** el sistema ya está publicado y el APK 1.3.11 firmado apunta al dominio real\n"
        "> (`SERVIDOR_DE_PRODUCCION` en `tools/fijar-servidor-terreno.mjs`). Los puntos 1 a 3 no se comprobaron uno por\n"
        "> uno en el VPS (**sin verificar**); la lista queda como registro.\n",
    ),
    # 9. Clave de respaldos fuera del servidor.
    (
        "  pierde la máquina y quedan los respaldos pero no la clave, no se recupera nada.\n",
        "  pierde la máquina y quedan los respaldos pero no la clave, no se recupera nada. Al 2026-11-30 la clave sigue\n"
        "  definida en el servidor (`backup.backup.password`, verificado 2026-11-30); la copia fuera del servidor,\n"
        "  **sin verificar**.\n",
    ),
    # 10. APK firmado.
    (
        "el patrullero sólo opera con el APK, y el APK firmado\nes lo que falta (ver «Fase 3» al final).",
        "el patrullero sólo opera con el APK, ~~y el APK firmado\nes lo que falta~~ — **RESUELTO**: releases "
        "firmadas `v1.3.10` (2026-11-26) y `v1.3.11` (2026-11-29, PR #381), verificado 2026-11-30 en GitHub (ver "
        "«Fase 3» al final).",
    ),
    # 11. activitylog:clean.
    (
        "- **El `activitylog:clean` global no borra nada en producción.** El comando de spatie usa",
        "- ~~**El `activitylog:clean` global no borra nada en producción.**~~ — **RESUELTO** en `24b09cc2` "
        "(2026-10-02): `routes/console.php` lo agenda con `--force`, y el del canal `vecino` también. Que la purga "
        "esté corriendo en producción queda **sin verificar**. Texto original: El comando de spatie usa",
    ),
    # 12. Segundo factor.
    (
        "- No usa SSO: la autenticación es propia, con segundo factor por correo.",
        "- No usa SSO: la autenticación es propia, con segundo factor por llave de acceso, aplicación autenticadora o\n"
        "  código por correo (`config/muni-mfa.php`, `metodos_permitidos`).",
    ),
    # 13. Clave de los respaldos (Bloque 1).
    (
        "4. **La clave de los respaldos.** `BACKUP_ARCHIVE_PASSWORD` está con el marcador que",
        "4. ~~**La clave de los respaldos.**~~ — **RESUELTO** lo de la clave real: está definida en el servidor "
        "(`backup.backup.password`, verificado 2026-11-30). **Sigue abierto** guardarla fuera del servidor (sin "
        "verificar). Texto original: `BACKUP_ARCHIVE_PASSWORD` está con el marcador que",
    ),
    # 14. Firma de release.
    (
        "- **Firma de release del APK — falta el keystore, no el código.** El workflow ya firma",
        "- ~~**Firma de release del APK — falta el keystore, no el código.**~~ — **RESUELTO**: el keystore existe y "
        "su respaldo cifrado está en `secretos-graneros` #44 (según dev-ec; sin verificar por esta vía); las releases "
        "firmadas `v1.3.10` y `v1.3.11` están publicadas (verificado 2026-11-30 en GitHub). Texto original: El "
        "workflow ya firma",
    ),
    # 15. a) Keystore y secretos.
    (
        "### a) Keystore y los cuatro secretos — César / Municipalidad\n",
        "### a) ~~Keystore y los cuatro secretos~~ — **RESUELTO** — César / Municipalidad\n\n"
        "> **2026-11-30:** el keystore existe y su respaldo cifrado está en `secretos-graneros` #44 (según dev-ec; sin\n"
        "> verificar por esta vía). Las releases firmadas `v1.3.10` y `v1.3.11` están publicadas (verificado 2026-11-30\n"
        "> en GitHub). Lo de abajo queda como registro de cómo se hizo.\n",
    ),
    # 16. a.1) environment.
    (
        "#### a.1) CREAR el environment `apk-firmado` en GitHub — César, y no es opcional\n",
        "#### a.1) CREAR el environment `apk-firmado` en GitHub — César, y no es opcional\n\n"
        "> **Estado al 2026-11-30 (verificado con la API de GitHub):** el environment existe y sólo admite despliegues\n"
        "> desde etiquetas `v*` (paso 3; según dev-ec, desde el 30-nov). **Sigue abierto el paso 2:** no tiene\n"
        "> *Required reviewers*, así que quien pueda empujar una etiqueta `v*` todavía firma sin revisión.\n",
    ),
    # 17. a.2) host.
    (
        "#### a.2) CONFIRMAR el host de producción de la app — César\n",
        "#### a.2) ~~CONFIRMAR el host de producción de la app~~ — **RESUELTO** — César\n\n"
        f"> **2026-11-30:** `{URL}` responde 200 (verificado 2026-11-30) y es el valor de\n"
        "> `SERVIDOR_DE_PRODUCCION`, contra el que se compiló la release `v1.3.11`.\n",
    ),
    # 18. e) lápida.
    (
        "### e) Desplegar la lápida y anotar la fecha — César (ops)\n",
        "### e) ~~Desplegar la lápida~~ — **RESUELTO**; falta anotar la fecha y borrar `sw.js` — César (ops)\n\n"
        "> **2026-11-30 (verificado):** en producción `/sw.js` responde 200 `text/javascript` con\n"
        "> `registration.unregister`, y `/terreno` responde 404. La fecha de despliegue de la lápida no está anotada\n"
        "> (**sin verificar**), así que el borrado de `public/sw.js` a los 30 días sigue abierto.\n",
    ),
    # 19. Rechazo del APK viejo (§i).
    (
        "- **Rechazo del APK viejo por versión en el servidor** (cambio de API, decisión de César): sin él, revocar no impide",
        "- ~~**Rechazo del APK viejo por versión en el servidor**~~ — **RESUELTO** en `e5274009` (2026-10-01): "
        "`ExigirVersionMinimaDeTerreno` responde 426 a un APK cuyo `X-Terreno-Version` es menor que "
        "`TERRENO_VERSION_MINIMA`. El valor de esa variable en producción queda **sin verificar** (en 0 no rechaza "
        "a nadie). Texto original: (cambio de API, decisión de César): sin él, revocar no impide",
    ),
    # 20. Rechazo del APK viejo (§j.3).
    (
        "3. **El servidor no rechaza un APK viejo** (ya anotado arriba en §i)",
        "3. ~~**El servidor no rechaza un APK viejo**~~ — **RESUELTO** en `e5274009` (ver §i; el valor de "
        "`TERRENO_VERSION_MINIMA` en producción, sin verificar). Texto original: (ya anotado arriba en §i)",
    ),
    # 21. Puerta: environment.
    (
        "      producción está confirmado (a.2).\n",
        "      producción está confirmado (a.2). *(2026-11-30: existe y sólo firma desde etiquetas `v*`, y el host está\n"
        "      confirmado; **faltan los revisores obligatorios**, por eso sigue sin marcar.)*\n",
    ),
    # 22. Puerta: secretos y release.
    (
        "- [ ] Cuatro secretos cargados y una release etiquetada **desde la rama** con el workflow verde (firma, `versionCode`, no depurable).\n",
        "- [x] Cuatro secretos cargados y una release etiquetada **desde la rama** con el workflow verde (firma, `versionCode`, no depurable).\n"
        "      *(Release `v1.3.11` publicada el 2026-11-29, verificado 2026-11-30 en GitHub; el run del workflow no se\n"
        "      revisó paso por paso.)*\n",
    ),
    # 23. Puerta: /terreno 404.
    (
        "- [ ] Recién entonces: merge (lo pide César)",
        "- [x] *(Verificado 2026-11-30: `/terreno` responde 404 en producción.)* Recién entonces: merge (lo pide César)",
    ),
    # 24. Grabación: estado.
    (
        "## Grabación de audio de terreno (2026-09-21): implementada y APAGADA\n",
        "## Grabación de audio de terreno (2026-09-21): implementada y APAGADA\n\n"
        "> **Estado al 2026-11-30:** en producción el interruptor `grabacion-de-terreno` figura **encendido** (tabla\n"
        "> `features`, verificado 2026-11-30), y este documento no registra cerradas las puertas de abajo. **Decide\n"
        "> César:** confirmar que están cumplidas o apagarlo (ver «Interruptores en producción (30-nov)», arriba).\n",
    ),
    # 25. Dictado: «sigue apagada».
    (
        "(`grabacion-de-terreno`, que sigue apagada e independiente)",
        "(`grabacion-de-terreno`, que es independiente; al 2026-11-30 figura encendida en producción, ver "
        "«Interruptores en producción (30-nov)»)",
    ),
    # 26. Sala: parte 1.
    (
        "- **La parte 1 (modo contingencia si Reverb cae) no está hecha**: sondeo, backoff, frescura, presencia",
        "- ~~**La parte 1 (modo contingencia si Reverb cae) no está hecha**~~ — **RESUELTO**: hecha en la rama "
        "`claude/sala-contingencia` (ver «Modo contingencia de la sala», más abajo; el código está en "
        "`resources/js/consola/sala/`, con `contingencia.test.ts`). Texto original: sondeo, backoff, frescura, presencia",
    ),
    # 27. Sala: bitácora sin plazo.
    (
        "- Las filas `sala-alertas` se purgarían con",
        "- *(2026-11-30: `activitylog:clean --force` está agendado desde `24b09cc2`, ver §4; que borre en producción, "
        "sin verificar.)* Las filas `sala-alertas` se purgarían con",
    ),
    # 28. Sala: parte 2.
    (
        "- La parte 2 del spec (métricas de alertas sin «Enterado», endpoint y widget) entera.",
        "- ~~La parte 2 del spec (métricas de alertas sin «Enterado», endpoint y widget) entera.~~ **RESUELTO**: ver "
        "«Métricas de alertas sin «Enterado»», más arriba (ruta `consola.sala.enterado` en `routes/consola.php`).",
    ),
    # 29. Fase 4.7.
    (
        "- **La Fase 4.7 (terreno, ronda 3) no está empezada**",
        "- *(2026-11-30: el rechazo por versión ya existe —`X-Terreno-Version` y `TERRENO_VERSION_MINIMA`, "
        "`e5274009`— y hay APK firmado; el resto de la 4.7 no se revisó.)* **La Fase 4.7 (terreno, ronda 3) no está "
        "empezada**",
    ),
    # 30. T2-2.
    (
        "- **T2-2 (PR #45): `demo:turno` duplica el flujo de pánico y no se probó con Reverb real.**",
        "- **T2-2 (PR #45): ~~`demo:turno` duplica el flujo de pánico~~ y no se probó con Reverb real.** La "
        "duplicación está **RESUELTA** en `56f36b1a` (2026-10-29): el simulador y `PatrulleroController` usan el mismo "
        "`RegistroDePanico`. La prueba con Reverb real **sigue abierta**. Texto original:",
    ),
    # 31. encryptHistory.
    (
        "- **PWA del vecino:** `DispositivoController:71` llama `Inertia::clearHistory()` pero el vecino no cifra el\n"
        "  historial; si importa el teléfono compartido, activar `encryptHistory` en `HandleInertiaRequestsVecino`.\n",
        "- ~~**PWA del vecino:** `DispositivoController:71` llama `Inertia::clearHistory()` pero el vecino no cifra el\n"
        "  historial; si importa el teléfono compartido, activar `encryptHistory` en `HandleInertiaRequestsVecino`.~~\n"
        "  **RESUELTO** en `5fccf865` (2026-09-30): `HandleInertiaRequestsVecino` llama `Inertia::encryptHistory()`.\n",
    ),
    # 32. Huella: estado.
    (
        "## Ingreso con huella en la app de terreno (2026-11-25): implementado y APAGADO\n",
        "## Ingreso con huella en la app de terreno (2026-11-25): implementado y APAGADO\n\n"
        "> **Estado al 2026-11-30:** `ingreso-con-huella` figura **encendido** en producción (tabla `features`,\n"
        "> verificado 2026-11-30). Las pruebas en teléfono real de abajo no constan hechas en este documento (**sin\n"
        "> verificar**).\n",
    ),
]

README = [
    (
        "En producción vive como isla en el VPS municipal y se llega por\ntúnel SSH: no está expuesto a internet.",
        f"En producción vive como isla en el VPS municipal y está publicado en\n`{URL}` (verificado 2026-11-30).",
    ),
]

DESPLIEGUE = [
    (
        "### El día que se publique\n",
        "### El día que se publique\n\n"
        f"> **2026-11-30:** ya está publicado en `{URL}` (responde 200 en `/`, `/login` y\n"
        "> `/admin/login`, y 204 en `/up`; verificado 2026-11-30). La lista queda como registro de lo que cambia junto.\n",
    ),
    (
        "## Grabación de audio de terreno (APAGADA): qué hace falta para encenderla\n",
        "## Grabación de audio de terreno (APAGADA): qué hace falta para encenderla\n\n"
        "> **Estado al 2026-11-30:** en producción el interruptor `grabacion-de-terreno` figura **encendido** (tabla\n"
        "> `features`, verificado 2026-11-30) y no consta acá el cierre de las puertas de abajo. **Decide César:**\n"
        "> confirmar que están cumplidas o apagarlo (`docs/PENDIENTE.md`, «Interruptores en producción (30-nov)»).\n",
    ),
]

TRABAJO = [
    ("docs/PENDIENTE.md", PENDIENTE),
    ("README.md", README),
    ("docs/DESPLIEGUE.md", DESPLIEGUE),
]

resultados = {}
errores = []
for ruta, ediciones in TRABAJO:
    texto = (raiz / ruta).read_text(encoding="utf-8")
    for numero, (actual, nuevo) in enumerate(ediciones, start=1):
        veces = texto.count(actual)
        if veces != 1:
            errores.append(f"{ruta}, edición {numero}: el texto actual aparece {veces} veces (se esperaba 1)")
            continue
        texto = texto.replace(actual, nuevo)
    resultados[ruta] = texto

if errores:
    print("NO SE ESCRIBIÓ NADA:")
    print("\n".join(errores))
    sys.exit(1)

for ruta, texto in resultados.items():
    (raiz / ruta).write_text(texto, encoding="utf-8")
    print(f"escrito {ruta}")
```

Verificación (desde la raíz del worktree; si no hay `vendor/`: `~/bin/carga-segura seg-docs30-install -- composer install --no-interaction` antes):

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-docs-30nov 1 '~/bin/carga-segura seg-docs30-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-docs-30nov tests/Feature/DocumentacionAlDiaTest.php'`
- Los demás candados que leen estos documentos: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-docs-30nov 1 '~/bin/carga-segura seg-docs30-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-docs-30nov tests/Feature/OrdenDeDespliegueDeLaFase3Test.php tests/Feature/Interruptores/InterruptorSinEscrituraTest.php tests/Feature/AudioCifradoEnReposoTest.php tests/Feature/PuertosDeProduccionTest.php tests/Feature/PuertaDelEmuladorAndroidCiTest.php tests/Feature/RetiroDeLaPwaDeTerrenoTest.php tests/Feature/Auditoria/C7DespliegueConPasosDeLaAuditoriaTest.php tests/Feature/AlertasTecnicas/VigilanciaDocumentadaTest.php tests/Unit/QueuePreforkRunbookDeEncendidoTest.php tests/Unit/DrenadoDelWorkerAlDesplegarTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-docs-30nov 1 'test "$(grep -c "^## Interruptores en producción (30-nov)$" docs/PENDIENTE.md)" = 1 && test "$(grep -c "no está expuesto a internet" README.md)" = 0 && test "$(git status --short | grep -vc -e " docs/PENDIENTE.md$" -e " docs/DESPLIEGUE.md$" -e " README.md$")" = 0'`

Commit: `git commit --only -m "docs: el estado al 30-nov, lo cerrado desde el 1-oct y los interruptores de producción" -- docs/PENDIENTE.md docs/DESPLIEGUE.md README.md`. Sin atribución a la IA.

## Tarea 2 — La cantidad de pruebas del README

`DocumentacionAlDiaTest` exige que el número de `README.md:54` (`make test      # suite Pest (N+ pruebas) …`) no supere las declaraciones reales ni quede más de 100 por debajo.

1. Contar, desde la raíz del worktree (es la misma cuenta de `pruebasDeclaradas()` en el test):

   ```bash
   grep -rhcE '^\s*(it|test)\(' tests/Feature tests/Unit --include='*.php' | paste -sd+ | bc
   ```

2. Si el número impreso es **igual** al de `README.md:54`, no se edita nada y la tarea no lleva commit (al 30-nov sobre `c6dbb691` los dos son 7049).
3. Si es **distinto**, reemplazar en `README.md:54` solo los dígitos que van antes de `+ pruebas)` por el número impreso. No se toca nada más de la línea.

Verificación:

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-docs-30nov 2 '~/bin/carga-segura seg-docs30-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-docs-30nov tests/Feature/DocumentacionAlDiaTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-docs-30nov 2 'test "$(grep -oE "\(([0-9]+)\+ pruebas\)" README.md | grep -oE "[0-9]+")" = "$(grep -rhcE "^\s*(it|test)\(" tests/Feature tests/Unit --include="*.php" | paste -sd+ | bc)"'`

Commit (solo si hubo cambio): `git commit --only -m "docs: el README declara la cantidad de pruebas que la suite tiene hoy" -- README.md`.

## Verificación final

`verificar.sh seg-docs-30nov final` con el comando de `DocumentacionAlDiaTest` de arriba, con el de los demás candados de documentación de la Tarea 1, con `red-team-fuzzer .` y con `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

- Código, tests, migraciones, `config/`, `.env.example`, workflows y `CHANGELOG.md`. Ningún interruptor se enciende ni se apaga.
- Cualquier otro ítem de `docs/PENDIENTE.md` que el script no nombre: se queda como está.
- `docs/PENDIENTES-TUTORIAL-Y-DEFECTOS.md`, `docs/DESPLIEGUE-POST-MAIN.md`, manuales y runbooks.
- El comentario de `tests/Feature/CabecerasDeSeguridadTest.php:236` («este sistema no está expuesto a internet»): es código de test; queda anotado en el informe para un carril propio.
- Agregar revisores a `apk-firmado`, decidir sobre `grabacion-de-terreno` y encender `queue-prefork`: son de César.
- Push, PR, merge. El informe `~/Dev/reports/muni/seguridad-pendientes-20261130.md` ya lo escribió el arquitecto.

## Crítica del plan

- El script se ensayó el 30-nov sobre una copia de los tres archivos tomada de `c6dbb691`: las 35 ediciones aplican (cada texto actual aparece una vez), el README conserva `7049+ pruebas` y `PHP 8.5`, y sobre la copia se comprobaron a mano las tres condiciones de `OrdenDeDespliegueDeLaFase3Test`. **Pest no se corrió** (el worktree no tiene `vendor/`): las verificaciones de arriba son la primera corrida real.
- Si la rama se actualiza con `origin/develop` antes de construir y otra sesión tocó estos documentos, el script falla sin escribir. Es lo buscado: se reporta y el arquitecto ajusta el plan.
- Lo marcado RESUELTO solo «según dev-ec» (keystore y su respaldo, Redis, índice de RUT) lo dice así en el texto. Lo que el arquitecto no pudo comprobar (envío de correo, copia externa de la clave de respaldos, valor de `TERRENO_VERSION_MINIMA`, fecha de la lápida, purga de la bitácora en producción, tres interruptores sin fila informada) queda escrito como «sin verificar» y no se tacha.
- El environment `apk-firmado` **no** se marca resuelto: la API de GitHub muestra la restricción a etiquetas `v*` y ningún revisor obligatorio.
- Plan mecánico de documentación; se sella con `ARQ_CRITICA_PLAN=0`.

PLAN_LISTO
