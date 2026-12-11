# Capturas 76 a 120 — Manual oficial Seguridad Graneros (5-dic-2026)

> Rango a cargo de este agente: **n.º 76 a 120** de
> `seguridad-manual-prep/capturas-necesarias.md`.
> Destino: `/home/cesar/Dev/reports/muni/seguridad-manual/img/captura-N.webp`.
> Entorno: app de demostración en `http://127.0.0.1:8099` (worktree
> `/home/cesar/ai-worktrees/seg-demo-capturas`, commit `b398cc00` = `origin/develop`).
> No se tocó el repositorio ni el borrador del manual.

## 1. Resumen

| Dato | Valor |
|---|---|
| Filas del rango | **45** (76 a 120) |
| Imágenes entregadas en `img/` | **44** |
| Pendientes | **1** (n.º 119) |
| Tomadas de cero en esta corrida | **5** (n.º 109, 115, 118, 120 y la 116) |
| Recapturadas por esta corrida | **5** (n.º 83, 89, 104, 111, 114) |
| Reutilizadas del material del repo (`docs/manual/img/roles/**`) | **28** |
| Variantes extra en `img/variantes/` | **5** (92-oscuro, 105-oscuro, 97-lectura, 114-lista, 117-telefono-emergencia) |

Las 44 imágenes se miraron una por una (las nuevas, con `Read` sobre el archivo
final; las heredadas, con `Read` sobre la copia en `img/`). Las 40 que ya
existían se auditaron con dos verificadores visuales en paralelo.

## 2. Tabla

| N.º | Estado | Archivo | Ruta / pantalla | Origen o motivo |
|---|---|---|---|---|
| 76 | Reutilizada | `img/captura-76.webp` | APK · «Ingresa a tu turno» | copia de `roles/patrullero/02-ingresa-a-tu-turno.webp` |
| 77 | Reutilizada | `img/captura-77.webp` | APK · «Para empezar» (tres tarjetas) | copia de `roles/patrullero/04-para-empezar.webp` |
| 78 | Reutilizada | `img/captura-78.webp` | APK · «Esperando que la central abra tu turno» | copia de `roles/patrullero/03-sin-turno-abierto.webp` |
| 79 | Reutilizada | `img/captura-79.webp` | APK · pantalla del turno | copia de `roles/patrullero/01-pantalla-del-turno.webp` |
| 80 | Reutilizada | `img/captura-80.webp` | APK · checklist de salida | copia de `roles/patrullero/05-checklist-marcado.webp` |
| 81 | Reutilizada | `img/captura-81.webp` | APK · ronda «En curso» | copia de `roles/patrullero/08-ronda-en-curso.webp` |
| 82 | Reutilizada | `img/captura-82.webp` | APK · incidente asignado | copia de `roles/patrullero/09-incidente-asignado.webp` |
| 83 | **Recapturada** | `img/captura-83.webp` | APK · «Cómo llegar» con distancia («A 1,9 km · ~4 min») | la anterior no mostraba distancia; se cambió por el material canónico `roles/patrullero/35-croquis-y-distancia.webp` |
| 84 | Reutilizada | `img/captura-84.webp` | APK · «Qué pasó» y foto | copia de `roles/patrullero/12-que-paso-y-foto.webp` |
| 85 | Verificada (propia) | `img/captura-85.webp` | APK · PÁNICO armado («¿SEGURO? TOCA DE NUEVO») | tomada antes; el material del repo mostraba el botón en reposo |
| 86 | Reutilizada | `img/captura-86.webp` | APK · procedimiento con pasos | copia de `roles/patrullero/19-procedimiento-pasos.webp` |
| 87 | Reutilizada | `img/captura-87.webp` | APK · diálogo de infracción | copia de `roles/patrullero/24-infraccion-confirmar.webp` |
| 88 | Verificada (propia) | `img/captura-88.webp` | APK · «Grabando · esta intervención queda registrada» | tomada antes; requiere el interruptor `grabacion-de-terreno` (encendido en el demo local, **apagado en producción**) |
| 89 | **Recapturada** | `img/captura-89.webp` | APK · «1 acción esperando señal» | la anterior mostraba «3 acciones esperando señal»; se cambió por `roles/patrullero/41-panico-sin-red.webp`, que dice literalmente «1 acción esperando señal» |
| 90 | Reutilizada | `img/captura-90.webp` | APK · cierre de turno con odómetro | copia de `roles/patrullero/32-cerrar-turno-odometro.webp` |
| 91 | Reutilizada | `img/captura-91.webp` | Panel · `/admin/turnos/create` | copia de `roles/operador/04-abrir-turno.webp` |
| 92 | Reutilizada (+ variante oscura) | `img/captura-92.webp` | Panel · `/admin/incidentes` con pestañas | copia de `roles/jefatura/23-incidentes-captura-de-camara.webp`; `img/variantes/captura-92-oscuro.webp` es la misma pantalla en tema oscuro |
| 93 | Verificada (propia) | `img/captura-93.webp` | Panel · «Agrupar con otro incidente» + columna «Confianza» | tomada antes (release 2); el repo no traía esa captura |
| 94 | Verificada (propia) | `img/captura-94.webp` | Panel · rol Gestión de riesgo | tomada antes (release 2) |
| 95 | Reutilizada | `img/captura-95.webp` | Panel · `/admin/vehiculos` | copia de `roles/administrador/08-moviles.webp` |
| 96 | Reutilizada | `img/captura-96.webp` | Consola · diálogo «Cancelar el incidente» | copia de `roles/supervisor/03-cancelar-el-incidente.webp` |
| 97 | Reutilizada (+ variante) | `img/captura-97.webp` | Panel · `/admin/respuestas-del-vecino` (lista) | copia de `roles/jefatura/04-respuestas-de-vecinos.webp`; `img/variantes/captura-97-lectura.webp` es el diálogo «Respuesta del vecino» (la lectura) |
| 98 | Reutilizada | `img/captura-98.webp` | Panel · «Cronología de audio» | copia de `roles/supervisor/10-cronologia-de-audio.webp` (recorte de la sección) |
| 99 | Reutilizada | `img/captura-99.webp` | Panel · diálogo «Ver el original con las caras» | copia de `roles/jefatura/15-ver-original-motivo.webp` |
| 100 | Reutilizada | `img/captura-100.webp` | Consola · `/consola/sala/incidentes/{id}/reproduccion` | copia de `roles/supervisor/08-reproduccion.webp` |
| 101 | Verificada (propia) | `img/captura-101.webp` | Panel · `/admin/solicitudes-arcop` | tomada antes; el repo no traía esa captura. Ver §7 (RUT) |
| 102 | Verificada (propia) | `img/captura-102.webp` | Panel · resolver ARCOP con fundamento | tomada antes |
| 103 | Reutilizada | `img/captura-103.webp` | Panel · `/admin/tipos-incidente` | copia de `roles/administrador/07-sla-propio-y-protocolo.webp` |
| 104 | **Recapturada** | `img/captura-104.webp` | Panel · `/admin/plantillas-cierre/create` (formulario «Crear plantilla de cierre») | la anterior era el listado; la fila pide el **formulario** |
| 105 | Reutilizada (+ variante oscura) | `img/captura-105.webp` | Panel · `/admin` | copia de `roles/jefatura/03-escritorio.webp`; `img/variantes/captura-105-oscuro.webp` es el escritorio en tema oscuro |
| 106 | Reutilizada | `img/captura-106.webp` | Panel · `/admin/reporte-operacion` | copia de `roles/jefatura/06-reporte-de-operacion.webp` |
| 107 | Reutilizada | `img/captura-107.webp` | Panel · `/admin/reporte-tendencias` | copia de `roles/jefatura/07-tendencias-por-tipo.webp` |
| 108 | Reutilizada | `img/captura-108.webp` | Panel · `/admin/tablero-de-gestion` | copia de `roles/jefatura/09-tablero-de-gestion.webp` |
| **109** | **TOMADA** | `img/captura-109.webp` | `/admin/incidentes/{id}` (folio 2026-000114) → diálogo «Entregar una copia del audio» | jefatura; el botón «Descargar» sólo aparece con el permiso `descargar_audio_de_terreno` |
| 110 | Reutilizada | `img/captura-110.webp` | Panel · `/admin/usuarios/create` | copia de `roles/administrador/04-crear-usuario.webp` |
| 111 | **Recapturada** | `img/captura-111.webp` | Panel · `/admin/shield/roles/3/edit` → «Editar supervisor» con las casillas de permisos | la anterior era el listado de roles; la fila pide **un rol abierto** |
| 112 | Reutilizada | `img/captura-112.webp` | Panel · diálogo «Revocar acceso de terreno» | copia de `roles/administrador/14-revocar-acceso-de-terreno.webp` |
| 113 | Verificada (propia) | `img/captura-113.webp` | Panel · diálogo «Restablecer segundo factor» | tomada antes (release 2) |
| 114 | **Recapturada** | `img/captura-114.webp` | Panel · `/admin/auditoria` con el panel de **Filtros** abierto (Fecha: Hoy) | la anterior tenía el panel de filtros cerrado; la fila dice «con filtro». La versión con la tabla suelta quedó en `img/variantes/captura-114-lista.webp` |
| **115** | **TOMADA** | `img/captura-115.webp` | `/admin/salud-del-sistema` · las diez revisiones en **Bien** | administrador; ver §4 (entorno sano) |
| **116** | **RECAPTURADA** | `img/captura-116.webp` | `/admin/salud-del-sistema` · una sola fila en **Mal** («Tareas programadas») | reemplaza la imagen anterior, que además traía «Correo» en Atención |
| 117 | Verificada (propia) (+ variante) | `img/captura-117.webp` | Panel · `/admin/interruptores-del-sistema` (lista de interruptores) | tomada antes; `img/variantes/captura-117-telefono-emergencia.webp` muestra el «Teléfono de emergencia municipal · 1511», que en la lista queda fuera de cuadro |
| **118** | **TOMADA** | `img/captura-118.webp` | `/admin/onboarding-tours` | administrador; lista de tours con «Previsualizar» y «Editar» |
| **119** | **PENDIENTE** | — | `/` → pie del sitio público | el texto legal **todavía no está corregido**: `resources/views/components/sitio/pie.blade.php:23` sigue diciendo «se tratan según la Ley 21.719». Ver §5 |
| **120** | **TOMADA** | `img/captura-120.webp` | correo «Aviso sin atender · Folio 2026-000123» | correo real generado por `php artisan avisos:escalar` en el entorno demo; ver §6 |

## 3. Las que tomé en esta corrida

| N.º | Cómo se tomó | Notas de calidad |
|---|---|---|
| 109 | Playwright, 1440×900, tema claro, sesión de **jefatura** | el modal «Entregar una copia del audio» con «Motivo y destinatario» y «Destinatario»; detrás, el widget «Cronología de audio» con el botón «Descargar». La transcripción del audio de demo dice «DEMO (FICTICIO)» |
| 115 | Playwright, 1440×900, tema claro, sesión de **administrador** | las diez tarjetas en «Bien», sin banners de alerta |
| 116 | Playwright, 1440×900, tema claro, sesión de **administrador** | exactamente una fila en rojo: «Tareas programadas — Mal: Sin señal…» |
| 118 | Playwright, 1440×900, tema claro, sesión de **administrador** | «Tours de onboarding» con «Panel de Administración · Tour Inicial» (7 pasos, activo) y «Previsualizar»/«Editar» |
| 120 | correo renderizado por la propia app (`MailMessage::render()`) + captura en el navegador | el correo REAL que produce `avisos:escalar`: asunto, cuerpo con escudo y marca municipal, botón «Abrir el incidente», pie institucional |

Todas en WebP, calidad 88 (`cwebp -q 88 -m 6`), sin cursor y sin zoom. Los
tamaños respetan la tabla: 824×1830 (412×915 a 2×) para las filas 76-90 de la app
de terreno y 1440×900 para las del panel. Excepción: la 120 mide 1440×999, que es
la altura real del correo completo (recortarla cortaría el pie institucional).

## 4. Nota de honestidad sobre la n.º 115 (salud del sistema «todo verde»)

En el entorno de demostración **no hay worker de cola, ni planificador, ni Reverb, ni
correo real**, así que esa pantalla sale con filas en rojo o en ámbar. Para poder
mostrar el estado «todo verde» que pide el manual, se preparó un entorno sano
**sólo para esta captura**:

1. Se levantó una segunda instancia de la misma app en `http://127.0.0.1:8098`
   (ya apagada) con variables de entorno de una instalación sana:
   `BROADCAST_CONNECTION=reverb`, `REVERB_APP_KEY=…`, `MAIL_MAILER=smtp`,
   `MAIL_USERNAME=…` (modo «autenticado»). Con eso «Tiempo real» y «Correo» salen
   en «Bien».
2. Se marcaron los latidos del worker y del planificador
   (`App\Support\Salud\Latido::marcar('cola')` y `…('planificador')`), que es
   exactamente lo que hacen esos procesos al pasar. Con eso «Entrega de avisos» y
   «Tareas programadas» salen en «Bien».
3. Se registraron aplicación autenticadora + códigos de recuperación para los dos
   administradores de demo (`admin@seguridad.test` y `admin2@seguridad.test`), que
   es lo que pide la revisión «Administradores con método fuerte».

Sin esos tres puntos, la pantalla muestra lo que el entorno real muestra y la
captura «todo verde» no existe. **Lo que se ve en la imagen es la pantalla real
del código de producción; lo que se falseó es el estado del entorno de demo, no
la interfaz.** La n.º 116 se tomó en esa misma instancia, con el latido del
planificador sin marcar, para que la única fila roja sea «Tareas programadas».

Estado que quedó en la base de demostración (si se quiere volver atrás):

```bash
cd /home/cesar/ai-worktrees/seg-demo-capturas
php artisan tinker --execute="
  foreach (['admin@seguridad.test','admin2@seguridad.test'] as \$c) {
    \$u = App\Models\User::where('email', \$c)->first();
    \$u->app_authentication_secret = null; \$u->save();
    Illuminate\Support\Facades\DB::table('mfa_recovery_codes')->where('user_id', \$u->id)->delete();
  }
  Illuminate\Support\Facades\Cache::forget('latido:cola');
  Illuminate\Support\Facades\Cache::forget('latido:planificador');
"
```

## 5. Pendiente: n.º 119 (pie del sitio público)

La fila pide el pie **con el texto legal corregido**. En `origin/develop` el pie
sigue con el texto viejo:

> `resources/views/components/sitio/pie.blade.php:23`
> «Los datos personales que se entregan en este sistema se tratan según la Ley
> 21.719, solo para el aviso que los pide.»

La fórmula correcta, según `seguridad-manual-prep/textos-ley-a-corregir.md`, es
«el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de
octubre de 2027» (hoy rige la Ley 19.628). Mientras ese cambio no esté en el
código, cualquier captura del pie mostraría el texto viejo y contradiría el §13.3
del propio manual. Por eso **no se entregó `img/captura-119.webp`**. (El mismo
bloqueo está anotado en `PENDIENTES.md`, punto 7.)

Queda lista la toma, para cuando se aplique el texto:

- referencia ya capturada con el texto actual (móvil 412×915):
  `/home/cesar/Dev/reports/muni/seguridad-manual-pruebas/pie-119-referencia.png`
- script de toma reutilizable: `/tmp/capturas-seg/tomar.mjs` con el paso
  `{"ir": "/", "esperarTexto": "Preguntas frecuentes", "scrollAbajo": true}`

## 6. Nota de la n.º 120 (correo «Aviso sin atender»)

- El correo es real: lo produjo `php artisan avisos:escalar` en el entorno de
  demostración (folio 2026-000123, tipo Robo, Los Aromos 245, Villa Los Aromos —
  datos de la población ficticia).
- **Los destinatarios reales no son el operador**: el primer escalón manda a
  supervisor y administrador (`PoliticaDeAvisos::rolesDelPrimerEscalon()`), y el
  segundo escalón suma a jefatura. La tabla de `capturas-necesarias.md` pide
  «Operador» como rol de esa fila; conviene corregir esa fila o el texto del
  manual (§12.1), que hoy dice «a la central y al escalón superior».
- La imagen arma una cabecera simple con los encabezados reales del mensaje
  (De / Para / Asunto / Fecha) sobre el cuerpo que genera la aplicación. No hay
  cliente de correo simulado: es el HTML del mailable con el escudo incrustado.
- La URL que aparece en el pie del correo es la del entorno local
  (`http://127.0.0.1:8099/...`): si el manual va a producción, hay que rehacer
  esa captura contra el dominio real.

## 7. Hallazgos para la fusión y para el dueño del manual

**Textos del manual que no calzan con la realidad (o con la imagen):**

1. **N.º 91** — el manual dice «Turnos», «Nuevo»; la pantalla se llama
   «Abrir turno» (`app/Filament/Resources/Turnos/Pages/CreateTurno.php`:
   `title = 'Abrir turno'`, `label('Abrir turno')`). La imagen está bien; hay que
   corregir el texto.
2. **N.º 89** — la imagen dice «1 acción esperando señal» y el cuerpo del §8.7
   habla de «N acciones esperando señal» y de «Todo enviado — No queda nada en
   cola.» La imagen no muestra esa segunda frase; si se quiere ilustrarla, falta
   una captura nueva.
3. **N.º 96 y 100** — son pantallas de la **consola** («Sala de operaciones»), no
   del panel de administración; el capítulo 9 los describe como panel.
4. **N.º 78** — el título visible es «Esperando que la central abra tu turno»; el
   pie de foto decía «No tienes un turno abierto». El cuerpo del manual usa el
   título correcto.
5. **N.º 114** — el manual dice «El sistema dice «N de M eventos coinciden con el
   filtro.»»; la captura con el panel de filtros abierto muestra «Filtros
   activos · Fecha: Hoy», que es el estado real del filtro.

**Datos que conviene revisar antes de publicar:**

6. **N.º 101** — la lista de ARCOP muestra los titulares con RUT
   (p. ej. «Hugo Vidal Castro (44.567.342-0)»). Son del elenco ficticio y los
   dígitos verificadores no validan, así que no identifican a nadie real, pero en
   un documento oficial conviene saberlo: si César prefiere que no se publiquen
   RUTs con formato, hay que ocultar la columna «Titular» (el selector de
   columnas de Filament lo hace) y rehacer esa imagen.
7. **N.º 76, 78 y 90** — las capturas de la app de terreno muestran la URL de
   desarrollo: «Servidor: http://127.0.0.1:8074» (n.º 76) y el pie
   «v1.0.0 · 127.0.0.1:8074» (n.º 78 y 90). En producción ese campo muestra el
   dominio real, así que estas tres hay que rehacerlas con la URL buena antes de
   imprimir el manual.

**Sobre los banners del panel:** en algunas capturas heredadas sale el aviso
«Los avisos no están saliendo — Caído» y el de «Con un solo método…». Son parte
real de la interfaz (el entorno no tiene worker de cola) y no son un defecto de
la captura. Marcar los latidos (§4) los quita.

## 8. Observaciones de método

1. Las filas con tema **A** (claro y oscuro) tienen una sola imagen cada una en
   el manual: se entregó la de tema **claro**. Se agregaron como variantes las
   de tema oscuro del panel (n.º 92 y 105), tomadas con
   `localStorage['filament:theme:mode']='dark'` (no la clave `theme`, que en
   Filament 5 no controla nada). Las de la app de terreno (n.º 76, 79, 82, 85) no
   tienen versión oscura: el APK no está en marcha en este entorno.
2. La base de demostración se re-siembra cada cierto tiempo y **cambian los ids
   de los incidentes**: una captura que apunte a `/admin/incidentes/2360` puede
   dar 404 al día siguiente. La n.º 109 se tomó resolviendo el folio
   (`2026-000114`) en el momento.
3. Los banners de alerta del panel dependen del latido del worker, que vive en
   la caché con una ventana de 5 minutos: si se quiere una captura limpia, hay
   que marcarlo justo antes (script: `/tmp/capturas-seg/marcar-latido.php`).
4. Material de esta corrida (scripts y PNG intermedios) en
   `/tmp/capturas-seg/`.
