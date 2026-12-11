# Plan: comprobante de inscripción y voucher de puesto por correo, con PDF adjunto

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones` (sobre las correcciones de
`copilot-optin-r1` y `copilot-optin-r2`; el aviso vigente es v2). No tocar `.claude/`. Reglas: TDD (test rojo primero), commit por tarea `git commit --only -- <rutas>`, español
Conventional Commits, sin Co-Authored-By, sin push. Verificación con
`2>&1 | tee -a .superpowers/minimax/voucher-correo/verificacion.txt`: `make test` (contenedor PHP 8.5.12), PHPStan
dentro del contenedor (`docker compose -f docker-compose.yml -f docker-compose.override.yml exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G`),
Pint, bats con `PATH=/usr/local/bin:/usr/bin:/bin bats tests/bats`, `composer audit` sin avisos.
No modificar aserciones de tests existentes salvo lo que este plan indica.

## Contexto (relevado por el arquitecto)
- Hoy: `ConfirmacionController::avisar` (~205-235) manda `InscripcionRecibida($numero, $feria)`; `InscripcionController`
  (~400-415) manda `PuestoAsignado($feria, $nombre, $puestos)` con el nombre sacado de `espejo()`. Ninguno adjunta nada.
- `barryvdh/laravel-dompdf ^3.1` ya está en `composer.json`. El correo sale por `TransporteGraph` de
  laravel-muni-shared, que manda el MIME crudo: los adjuntos viajan solos; límite 4 MB por correo.
- El panel (otro repo, en paralelo) agrega al documento `ferias/{feriaId}` los campos opcionales `lugarEvento`,
  `pagoLugar`, `pagoHorario`, `pagoFechaLimite` (`YYYY-MM-DD`), `reasignaSinPago` (bool); ya existen `nombre`,
  `fechaInicio`, `fechaFin` (timestamp) y `normasComprobante` (texto multilínea opcional). Cada elemento de
  `puestosAsignados` de la inscripción es `{sector, numero, monto?}` (monto entero CLP).
- Inscripción: `nombrePersona`, `rutId` (cuerpo+DV sin puntos ni guion, p. ej. `123456785`), `email`, `giro`, `numero`,
  `creadoEn`, `confirmadoEn`.
- Minimización (Ley 21.719): el PDF y el correo llevan nombre, **RUT parcial**, giro; NUNCA RUT completo, teléfono,
  dirección, comuna, edad, género ni correo.

## Tarea 1 — Leer la feria
Contrato `RepositorioFerias::feria(string $feriaId): ?array` (documento `ferias/{feriaId}` decodificado; timestamps como
string ISO-8601; null si no existe). Implementarlo en `FirestoreRest` con el mismo `leer()`/`decodificar()` que
`inscripcion()`, y en `tests/Fakes/RepositorioFeriasEnMemoria.php` (con un setter para los tests). Test en
`FirestoreRestHttpTest` con `Http::fake()` (documento con timestamp, string, bool → array esperado; 404 → null) y en
`RepositorioFeriasEnMemoriaTest`.

## Tarea 2 — RUT parcial (test EXACTO)
`Rut::parcial(string $rutId): string` en `app/Ferias/Rut.php`: formatea con puntos y oculta los tres últimos dígitos del
cuerpo. Agregar a `tests/Unit/Ferias/RutTest.php`:
```php
it('muestra el RUT parcial sin los tres últimos dígitos del cuerpo', function () {
    expect(Rut::parcial('123456785'))->toBe('12.345.***-5')
        ->and(Rut::parcial('76543216'))->toBe('7.654.***-6')
        ->and(Rut::parcial('1234567K'))->toBe('1.234.***-K')
        ->and(Rut::parcial('basura'))->toBe('');
});
```
(Entrada que no es cuerpo numérico + DV `[0-9K]` → `''`.)

## Tarea 3 — Normas del comprobante en PHP
`app/Ferias/NormasComprobante.php`: puerto FIEL de `/tmp/ai-worktrees/venta-puestos-clon-firebase/app/src/lib/normasComprobante.js`
(leerlo completo): constante con el texto por defecto idéntico a `NORMAS_POR_DEFECTO` (mismas cadenas, carácter por
carácter) y `desde(?string $texto): array{titulo:string,intro:string,items:list<string>,cierre:string,aceptacion:string}`
con las mismas reglas de lectura (sin texto → por defecto; limpieza de asteriscos y espacios; numeración quitada;
aceptación fija). Test `tests/Unit/Ferias/NormasComprobanteTest.php` que porte los casos de
`/tmp/ai-worktrees/venta-puestos-clon-firebase/app/tests/unit/normasComprobante.test.js` y
`normasComprobanteLimites.test.js` (mismas entradas, mismas salidas).

## Tarea 4 — Datos del voucher
`app/Ferias/Voucher/DatosVoucher.php` (final, readonly, con `toArray()`/`fromArray()` para viajar en la cola):
`DatosVoucher::desde(?array $feria, array $inscripcion, string $feriaId): self` con:
- `feria` (nombre o el id si no hay feria), `fechas` (texto es-CL en `America/Santiago`: "7 de diciembre de 2026" o
  "7 al 9 de diciembre de 2026"; vacío si faltan), `lugarEvento`;
- `numero`, `inscritoEl` (`confirmadoEn` o `creadoEn`, "24 de octubre de 2026, 14:05"), `nombre`, `rutParcial`
  (`Rut::parcial`), `giro`;
- `puestos` (lista `{sector, numero, monto|null}`) y `total` (suma de montos; null si algún puesto no trae monto);
- `pago`: `lugar`, `horario`, `fechaLimite` (texto es-CL), `reasigna` (bool) — cada uno null si falta;
- `normas` (`NormasComprobante::desde($feria['normasComprobante'] ?? null)`);
- `contacto`: `config('ferias.contacto_datos')`, por defecto `fomentoproductivo@municipalidadgraneros.cl`
  (agregar a `config/ferias.php` leyendo `FERIAS_CONTACTO_DATOS`; nunca en el código fuera de config).
Test `tests/Unit/Ferias/DatosVoucherTest.php`: armado completo; sin feria (null) no falla; campos de pago ausentes →
null; `toArray()`/`fromArray()` ida y vuelta; `toArray()` no contiene las claves `rutId`, `telefono`, `email`,
`direccion`, `comunaOrigen`, `edad`, `genero` aunque la inscripción las traiga.

## Tarea 5 — PDF
Vista `resources/views/ferias/pdf/voucher.blade.php` (una sola, con `$tipo` = `inscripcion` | `puesto`) y servicio
`app/Ferias/Voucher/GeneradorPdf.php` `generar(DatosVoucher $d, string $tipo): string` (bytes del PDF) con dompdf:
`isRemoteEnabled=false`, `isPhpEnabled=false`, `chroot` a `resource_path()`, fuente DejaVu Sans, A4, solo `{{ }}`
(nunca `{!! !!}`). Contenido, en orden:
1. Encabezado "Municipalidad de Graneros" y título: "Comprobante de inscripción" o "Voucher de puesto", con el nombre
   de la feria.
2. N° de inscripción en grande.
3. Feria: fechas y lugar del evento (si hay).
4. Inscrito: nombre, RUT parcial, giro, inscrito el.
5. Solo `puesto`: tabla sector / número / monto, y total (montos en CLP `$ 20.000`; si no hay monto, "Por confirmar").
6. Solo `puesto`: Pago — lugar, horario, fecha límite (solo las líneas presentes; si `reasigna`: "Si no pagas antes de
   la fecha límite, el puesto se reasigna."). Si no hay ningún dato de pago: "La municipalidad te indicará dónde y
   cuándo pagar."
7. Solo `puesto`: "Presenta este voucher (impreso o en tu celular) y tu cédula de identidad el día de la feria."
8. Solo `inscripcion`: "Estado: pendiente de asignación. Te avisaremos por correo si se te asigna un puesto."
9. Normas: título, intro, ítems numerados, cierre y la línea de aceptación.
10. Pie: "Consultas y derechos sobre tus datos personales: {contacto}. Tus datos se usan solo para administrar la feria."
Test `tests/Unit/Ferias/GeneradorPdfTest.php`: los bytes empiezan con `%PDF-`; la vista renderizada (`view(...)->render()`)
de cada tipo contiene lo de su tipo y no lo del otro; un nombre de feria `<script>x</script>` sale escapado; sin datos
de pago aparece el texto de reemplazo; el HTML no contiene el RUT completo.

## Tarea 6 — Correos con el adjunto
- `InscripcionRecibida`: recibe `array $datos` (de `DatosVoucher::toArray()`); cuerpo con número, feria, fechas, estado
  pendiente y "Adjuntamos tu comprobante de inscripción"; adjunta `comprobante-inscripcion-{numero}.pdf`
  (`attachData`, mime `application/pdf`), generado en `toMail` (corre en el worker de la cola).
- `PuestoAsignado`: recibe `array $datos`; cuerpo con puestos, total, pago (mismas reglas que el PDF) y "Adjuntamos tu
  voucher"; adjunta `voucher-puesto-{numero}.pdf`.
- Todo texto de Firestore pasa por `TextoSeguro::paraCorreo` como hoy. Nombres de archivo: `numero` saneado a
  `[A-Za-z0-9-]`.
- `ConfirmacionController::avisar` y la notificación de asignación en `InscripcionController` leen
  `$this->repo->feria($feriaId)` (dentro del mismo try que ya existe; si leer la feria falla, se arma igual con
  `feria = null`, no se pierde el correo). Ajustar los tests existentes que construyen estas notificaciones SOLO en
  la firma del constructor.
Tests nuevos `tests/Feature/Ferias/VoucherCorreoTest.php`: confirmar una inscripción → `InscripcionRecibida` con 1
adjunto PDF llamado `comprobante-inscripcion-<n>.pdf`; notificar asignación → `PuestoAsignado` con
`voucher-puesto-<n>.pdf`; el `toMail` renderizado no contiene RUT completo, teléfono ni correo; con la feria sin datos
de pago el correo dice "La municipalidad te indicará dónde y cuándo pagar."; si `repo->feria()` lanza, el correo igual se
envía.

## Verificación
Todo lo de la cabecera, más `docker build -t ferias-api:verif .` OK (dompdf y fuentes en la imagen).

## Fuera de alcance
Panel (otro repo), despliegue, QR, voucher en el formulario público.

PLAN_LISTO
