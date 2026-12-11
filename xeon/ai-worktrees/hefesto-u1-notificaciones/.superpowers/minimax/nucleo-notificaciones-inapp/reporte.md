# Reporte del constructor — nucleo-notificaciones-inapp

## Desviaciones del plan (todas mínimas y justificadas)

1. **Tarea 1 — trait `RecibeNotificaciones` y `use` en `User` adelantados.** `tests/Feature/Notificaciones/ayudas.php`
   (Tarea 1) declara `ClienteDePrueba` con `use RecibeNotificaciones`; sin el trait, el archivo no carga y la Tarea 1 no puede
   ni ponerse en rojo por la razón correcta. Se creó el trait completo (solo depende de los modelos de la Tarea 1) y se agregó
   a `User`; también evita el error `trait.unused` de PHPStan en el pre-commit. La Tarea 2 no tuvo que tocarlos.
2. **Tarea 1 — `Canal::driver()`** devolvió la cadena `'App\\Notificaciones\\CanalEnApp'` (permitido por el plan) porque el
   pre-commit corre PHPStan y `CanalEnApp::class` aún no existía; en la Tarea 2 pasó a `CanalEnApp::class`.
3. **Tarea 2 — `Destinatario::validarTenant()`** (método estático público nuevo) para que `AvisoEnApp` valide el tenant
   «como Destinatario» sin construir una persona falsa.
4. **Tarea 4 — test «una notificación escrita por Filament no expone su clase PHP».** El test del plan era contradictorio: exige
   `titulo = 'Nativa de Filament'` y a la vez `getContent()` `not->toContain('Filament')`. Se cambió la segunda aserción por
   `not->toContain('Filament\\\\')` y `not->toContain('DatabaseNotification')` (el nombre de la clase, con la barra escapada de JSON),
   que es lo que el test quería comprobar.

## Estado final

- Tareas 1–6 hechas, un commit local por tarea; verificación final (`final`) en verde: Feature (963 pasan, 23 saltadas, 1 riesgosa
  preexistente de `MfaCodeNotificationSeEnviaTest`), `tests/Generador` (591), PHPStan nivel 8 sin errores, Pint sin cambios.
- `red-team-fuzzer .`: 0 ALTO, 1 MEDIO — `{!! $cuerpo !!}` en `resources/views/emails/aviso.blade.php`: es lo que el plan
  prescribe; la seguridad descansa en `AvisoEnApp::sinMarkdown()` (escapa `<` y `>` y todo carácter de Markdown) y en el test
  «el correo no convierte el texto en enlaces, imágenes ni formato».
- `universal-pattern-detector --with-semgrep .`: 8 BAJO (clases/métodos grandes, entre ellos `AppServiceProvider::boot` y
  `AdminPanelProvider::panel`, preexistentes); el plan ya decidió que no hace falta patrón.
- Contenedores `u1-notif-mariadb-test` y `u1-notif-pg-test` detenidos.
- Los hooks de pre-commit reformatean con Pint tras el `git add`; dos commits (4 y 5) se enmendaron con `--amend --only` para
  incluir el test ya formateado. Ningún commit está publicado.

## Sin probar (parada con César, tal como pide el plan)

Campana y sección del perfil NO se vieron en navegador real: sin capturas, sin foco atrapado/`Esc`, sin contraste por píxel, sin
área táctil, sin anuncio del lector de pantalla, y sin `e2e/tests/accesibilidad.spec.ts` ampliado. Solo hay pruebas de Livewire/PHP.
