# Reporte diario automático a jefatura (Feature 7)

Fecha: 2026-11-24 · Carril asignado por la sesión coordinadora (dev-b4) a pedido de César.

## Intención

Todos los días a las 07:00 (America/Santiago), la jefatura recibe en su correo institucional un PDF con formato oficial de Graneros que resume el día anterior. Así se entera del estado de la operación sin entrar al panel.

## Contenido (solo agregados y folios; ningún dato personal)

Período: el día calendario anterior, de 00:00 a 24:00 en America/Santiago. Igual que `TableroDeGestion`, no se cuentan los incidentes agrupados (`agrupado_en_id`) ni los eliminados.

1. **Incidentes del día.** El total y una tabla por tipo × prioridad (alta, media, baja).
2. **Plazos.** Se cuentan cumplidos y vencidos con la misma regla que `TableroDeGestion::cumplimientoMensual` (`app/Services/Reportes/TableroDeGestion.php:217`):
   - cumplido: se asignó dentro de `plazoEnSegundos()`;
   - vencido: se asignó fuera del plazo, o no se asignó, sigue en `sin_confirmar` o `pendiente` y ya pasó el plazo.
3. **Atrasados ahora.** Incidentes de cualquier fecha que al generar el reporte siguen abiertos, sin asignar y fuera de plazo. Se muestran el total y hasta 50 folios, del más antiguo al más nuevo.
4. **Turnos y kilómetros.** Se delega en `ResumenOperacion::entre()` (turnos, horas, km, km estimados por GPS, turnos incompletos) y en `porVehiculo()`, que muestra el código del móvil y no es dato personal.
5. **Pánicos.** Incidentes de tipo `panico_patrulla` del día: total y folios.

No aparecen relatos, direcciones, coordenadas, nombres (ni de vecinos ni de funcionarios), teléfonos, correos ni RUT.

## Decisiones (del arquitecto; se pueden corregir)

- **El PDF se genera en la aplicación con dompdf** (`barryvdh/laravel-dompdf`, que ya está instalado pero sin usar). Replica el formato de `informe-graneros`: su paleta (teal `#0B5A64`, sol `#EAB02C`, rojo `#C93048`, texto `#1F2A2E`), el escudo a color en la portada y el lineal en el encabezado, y el pie «Municipalidad de Graneros · Uso interno · Página X de Y». La CLI `informe-graneros` vive en el equipo de César y no en el contenedor de producción, así que no se puede invocar desde un job. Los escudos se copian a `resources/pdf/` y se incrustan como data URI.
- **dompdf queda endurecido:** `enable_remote=false`, `enable_php=false`, `enable_javascript=false` y `chroot` en `resources/pdf`. Una vista nunca dispara peticiones salientes (anti-SSRF).
- **El PDF nunca toca el disco.** Se genera en memoria cuando se envía el correo (en `attachments()` del Mailable). La cola solo lleva la fecha y va cifrada. Si pasa de 3,5 MB, falla con un error sin datos, porque el transporte Graph rechaza más de 4 MB.
- **Destinatarios.** La lista va en la variable de entorno `REPORTE_DIARIO_DESTINATARIOS`, separada por comas, y se lee con `VariableDeEntorno::lista`. Las direcciones inválidas se descartan y se avisa cuántas fueron, sin escribirlas. Si la lista queda vacía, no se envía nada y se deja un warning. Se manda un correo por destinatario, para que nadie vea la lista.
- **Destinatarios editables desde el panel (agregado después).** Un administrador con sesión verificada por método fuerte (aplicación autenticadora, passkey o código de recuperación) los cambia en «Interruptores del sistema», hasta 10. Se guardan en la tabla `ajustes` y cada cambio queda auditado con las direcciones agregadas y quitadas. Si el panel tiene alguno, manda sobre `REPORTE_DIARIO_DESTINATARIOS`; si no, vale la variable. No hay lista de dominios permitidos.
- **Idempotencia.** Un candado de caché por fecha impide el envío doble. `--forzar` reenvía y `--fecha=AAAA-MM-DD` permite reenviar un día puntual.
- **Correo institucional.** Va con el tema de laravel-muni-shared, igual que los demás Mailables. El cuerpo lleva solo los totales y el PDF va adjunto.

## Fuera de alcance

Reportes semanales o mensuales, firmas, envío por WhatsApp y gráficos en el PDF.
