# Diseño: denuncias repetidas («posible mismo hecho»)

Fecha: 2026-11-18. Repo: seguridad-graneros. Slug: `denuncias-repetidas`.
Origen: idea del backlog `docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md:97` («Fusionar duplicados»).

## 1. Qué se pide

Cuando varios vecinos denuncian el mismo hecho, hoy la sala ve varios casos sin relación entre sí. Se quiere que el operador reciba una **sugerencia** de que una denuncia nueva puede ser el mismo hecho que otra reciente (cerca, en poco tiempo, mismo tipo) y que pueda unirlas o descartar la sugerencia con un gesto. Nunca se une solo. Cada denunciante conserva su folio y su acuse. Umbrales configurables, interruptor apagado por defecto, bitácora de quién decidió qué.

## 2. Cómo está hoy (leído en el código)

- **No existe «denuncia» como entidad.** Cada aviso es una fila de `incidentes`: la denuncia ciudadana crea un `Incidente` con `origen = ciudadano` y `estado = sin_confirmar` (`app/Services/Publico/RegistroDeDenunciaCiudadana.php:247-276`). El folio es del incidente y es lo que se le entrega al vecino (`app/Models/Incidente.php:172` y `:274`, `siguienteFolio()`).
- **El vecino sigue su aviso por folio + RUT** (`app/Support/Publico/BuscadorDeAviso.php:42`, `/consultar`) y recibe avisos por cambio de estado de SU incidente (`app/Listeners/AvisarAlVecino.php:64`, sobre `IncidenteCambioEstado`).
- **No hay ninguna relación incidente↔incidente.** Lo único parecido:
  - *Deduplicación del botón de emergencia* (`RegistroDeDenunciaCiudadana.php:153-222` y `:293-323`): al CREAR, un segundo toque de la misma conexión (huella de IP), mismo tipo, a menos de 100 m y dentro de 120 s devuelve el incidente anterior en vez de crear otro. Es anti-repetición de UNA persona, automática y antes de que exista la fila. No sirve para dos vecinos distintos (otra conexión) ni decide nada el operador. No se toca.
  - *Vincular un procedimiento a un incidente* (`app/Http/Controllers/Api/ProcedimientoController.php:72-90`, `app/Filament/Resources/Procedimientos/Schemas/ProcedimientoForm.php:53`): liga la actuación de la patrulla (`procedimientos.incidente_id`) a un incidente de su turno. Es incidente↔procedimiento, no incidente↔incidente. No se toca.
  - *Antecedentes en la cuadra* (`app/Support/Consola/AntecedentesDeLaCuadra.php`): en la ficha de la sala, cuántos avisos hubo cerca en el último año, sólo cifras por tipo. Es el patrón técnico que este diseño sigue (servicio pequeño + dato en la ficha), pero responde otra pregunta (reincidencia histórica).
- **Hoy un duplicado se descarta o se cancela a mano**, con motivo (`docs/manual/roles/operador.md:30`, `:178`, `:372`). El vecino de ese aviso ve su caso cancelado.
- **Dónde mira el operador:** la consola React `/consola/sala`. Las tarjetas vienen del store en vivo (`IncidenteDeSalaData`, evento `incidente.creado`); la **ficha** se pide al abrirla (`GET /consola/sala/incidentes/{incidente}/ficha`, `SalaController::ficha`, `ArmadorDeFicha`). El panel Filament conserva el listado y la edición de incidentes, pero la operación diaria es la sala.

## 3. Etapas

### Etapa 1 (este plan): sugerir y descartar

No depende de ninguna decisión abierta: no cambia el estado de ningún incidente ni lo que ve ningún vecino.

- **Regla de la sugerencia.** Para un incidente **abierto** que no sea pánico de patrulla, son candidatos los otros incidentes que cumplan todo:
  - mismo `tipo_incidente_id`;
  - no cancelados ni borrados, y que no sean pánico de patrulla (`turno_origen_id` nulo);
  - entraron con menos de `ventana_min` minutos de diferencia (antes o después);
  - **con coordenadas en los dos**: a `radio_m` metros o menos (haversine, `App\Support\Geo`);
  - **si a alguno le faltan coordenadas**: sólo si la dirección escrita es la misma tras normalizarla (minúsculas, espacios colapsados) y no está vacía. Sin coordenadas y sin dirección no se sugiere nada. Es la misma cautela que ya usa el botón de emergencia para sus avisos sin ubicación.
  - el par no fue descartado antes.
  Se muestran a lo más `maximo`, del más nuevo al más viejo.
- **Umbrales** en `config/despacho.php` → `mismo_hecho` (`radio_m` 200, `ventana_min` 60, `maximo` 5), sin variable de entorno, igual que `antecedentes`.
- **Interruptor** Pennant `sugerencia-de-mismo-hecho`, apagado por defecto. Apagado: la ficha lleva `mismo_hecho: null`, no se consulta nada y la ruta de descarte responde 404.
- **Dónde se ve:** en la ficha del incidente, sección «Posible mismo hecho», arriba de «Antecedentes en la cuadra». Por candidato: folio, estado, dirección, distancia (o «misma dirección escrita») y hora de entrada, con «Ver ficha» y «No es el mismo hecho».
- **Descartar** (`POST /consola/sala/incidentes/{incidente}/mismo-hecho/{otro}/descartar`): permiso `despachar_incidente`; sólo acepta un par que el sistema esté sugiriendo en ese momento (si no, 409); guarda el par ordenado en `descartes_de_mismo_hecho` (vale en los dos sentidos) y deja en `activity('despacho')` quién lo descartó y contra qué folio. La ficha lo muestra en el historial.
- **Privacidad.** Del otro aviso viaja sólo lo que la sala ya muestra de cualquier incidente (folio, estado, dirección, hora); nunca relato ni datos del reportante. El operador que ve la ficha ya tiene `view_any_incidente`, así que no se le revela nada nuevo. No se escribe nada en logs; la bitácora guarda ids y folios, no coordenadas ni datos personales. La tabla nueva no guarda datos de vecinos (dos ids de incidente y el id del funcionario).
- **Migración aditiva:** una tabla nueva, `descartes_de_mismo_hecho`. Ninguna columna existente cambia.

Límite conocido de la etapa 1: la sugerencia está en la ficha, no en la tarjeta. El operador la ve al abrir la ficha.

### Etapa 2 (otro plan, requiere decisiones): unir, y avisar en la tarjeta

- **Unir** = marcar un aviso como «parte de» otro (propuesta: `incidentes.unido_a_incidente_id` + quién y cuándo), conservando la fila y el folio de cada vecino. Toca la consulta por folio, la PWA del vecino, los avisos al vecino, la cola de la sala, las estadísticas y los plazos: por eso no entra acá.
- **Insignia «Posible repetido» en la tarjeta**, para que la sugerencia se vea sin abrir la ficha. Requiere que el estado en vivo de la sala conozca los pares descartados; conviene hacerlo junto con «unir», que también cambia ese estado.

## 4. Decisiones tomadas y sus riesgos

| Decisión | Riesgo |
|---|---|
| La sugerencia se calcula al abrir la ficha, en el servidor | El operador que no abre la ficha no la ve (se resuelve en la etapa 2). |
| «Mismo tipo» es el mismo `tipo_incidente_id` exacto | Dos vecinos que eligen tipos distintos para el mismo hecho no se sugieren. Es el criterio pedido; ampliarlo da falsos positivos. |
| Candidatos incluyen avisos ya resueltos dentro de la ventana | Puede sugerir un caso recién cerrado; es útil («la patrulla ya fue») y no revela nada nuevo. |
| Sin coordenadas: sólo dirección escrita idéntica | Dos formas de escribir la misma dirección no calzan (falso negativo, el lado seguro). |
| El descarte vale para el par en los dos sentidos y no caduca | Un descarte equivocado no se puede deshacer desde la pantalla (queda en la bitácora). |
| Sólo `despachar_incidente` puede descartar; quien sólo ve, ve la sugerencia sin el botón | Ninguno. |
| El interruptor no se suma a «Interruptores del sistema» del panel; se maneja con `php artisan feature` | Encenderlo requiere consola. Sumarlo al panel es una entrada más y un caso en `CambiadorDeInterruptoresTest`. |
| La normalización de dirección sale a `App\Support\Direccion` y el botón de emergencia delega en ella | Toca una línea del registro de emergencias; sus pruebas siguen en verde (comprobado). |

## 5. Decisiones que necesita César

1. **Umbrales de partida:** 200 m, 60 minutos, 5 candidatos. ¿Otros valores?
2. **Qué significa «unir» (etapa 2):**
   - ¿En qué estado queda el aviso que se une a otro? Hoy sólo existe «cancelado», y el vecino lo vería como cancelado.
   - ¿Qué ve el vecino del aviso unido en `/consultar` y en la PWA: el avance del caso principal, o un texto fijo («tu aviso se atiende junto con otros del mismo hecho»)?
   - ¿Se le avisa en el momento de unir? Con qué texto (pasa por Jurídica si menciona a otros denunciantes; no debe revelar que hubo otros ni cuántos).
   - ¿Los avisos unidos cuentan como incidentes separados en estadísticas y plazos?
   - ¿Se puede deshacer una unión? ¿Quién une: operador o supervisor?
3. **¿La sugerencia debe verse en la tarjeta** (insignia), además de la ficha? Propuesta: sí, en la etapa 2.
4. **¿El interruptor va también en «Interruptores del sistema»** del panel?
5. **¿Aceptas la regla sin coordenadas** (sólo dirección escrita idéntica)?
