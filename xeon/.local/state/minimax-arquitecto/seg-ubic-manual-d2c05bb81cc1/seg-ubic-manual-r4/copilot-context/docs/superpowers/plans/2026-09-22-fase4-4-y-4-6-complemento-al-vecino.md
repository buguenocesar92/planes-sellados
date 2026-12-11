# Fases 4.4 y 4.6 — lo que la consola no cubre: complemento al vecino y varias patrullas

Fecha: **2026-09-22** · Rama `fase4-completar`. Spec y plan en un solo documento (son cuatro
ítems chicos que no justifican dos archivos).

**Cómo encaja.** Las fases **4.2, 4.4 y 4.6** del análisis son la consola en tiempo real, y las
cubre `docs/superpowers/specs/2026-09-22-consola-tiempo-real-design.md` en cinco entregas (§3):
entrega 1 = 4.2 + núcleo de 4.4; entrega 2 = resto de 4.4 (F4-26 a F4-30); entrega 3 = 4.6a
(F4-43 consola, F4-45 consola, F4-47, F4-48); entrega 4 = 4.6b (F4-44, F4-49, F4-50, F4-51,
F4-55); entrega 5 = 4.8. **Este documento cubre lo que esas entregas dejan fuera:** F4-31 (varias
patrullas por incidente), F4-52 (aviso al vecino por correo), F4-53 (`/consultar` con última
actualización, motivo publicable y «agregar un dato») y F4-54 (comprobante imprimible). Los
cuatro son servidor + superficie pública; ninguno toca la consola, así que corren en paralelo con
sus entregas.

**Depende de:** F4-52 de **P2** (correo por Graph configurado) y de la entrega 1 (confirmar);
F4-53 de la Fase 4.5 (`Desenlace`); F4-31 de la entrega 2 (tarjeta de caso).

---

## Decisiones tomadas por César

| id | Decisión | Por qué |
|---|---|---|
| **E-P5** | **Sí, varias patrullas**: una **titular** (la de hoy, `incidentes.turno_id`, que no cambia) y N de **apoyo** en `incidente_apoyos` | Es aditivo: nada de lo existente cambia de forma; el APK y los reportes siguen leyendo la titular |
| **E-P7** | **Correo opcional** al vecino: casilla «avísame cuando cambie el estado», un correo al confirmar y otro al cerrar, **sin relato** y **sin plazo prometido** (el acuse dice «la central lo revisa»; no se publica un compromiso de horas) | Minimización; un plazo que la Dirección no fijó no se promete |
| **E-P9** | El «motivo publicable» de cierre es la **etiqueta del desenlace** (`Desenlace::label()`), nunca la nota ni el motivo de cancelación; la nota del vecino se guarda como `IncidenteNota` marcada «del vecino» | Lista corta, sin prosa interna hacia afuera |
| Comprobante | `window.print()` + hoja `@media print`, sin librería | Cero dependencias, cero terceros |

---

## Tareas

### Task 1: Varias patrullas por incidente (apoyo) — servidor y panel

**Modelo sugerido: Haiku.**

**Files:** migración `incidente_apoyos` (`incidente_id, turno_id, asignado_en, liberado_en, asignado_por_user_id`, único `(incidente_id, turno_id)` vivo), modelo `IncidenteApoyo`, `Incidente::apoyos()`, `Despachador::sumarApoyo(Incidente, Turno, User)` y `liberarApoyo()`, `IncidentesTable` («+1 apoyo»), acción «Sumar apoyo» en `IncidenteResource` (misma reja que asignar), `GET /turno` para la patrulla de apoyo: el incidente aparece con `rol: 'apoyo'` (clave nueva `Incidente.rol` en `tipos.ts`, `'titular' | 'apoyo'`), y el apoyo **no** puede resolver (solo la titular): 403 en `resolver` si el turno es de apoyo. Reportes: `ReporteOperacion` cuenta apoyos aparte. Tests: sumar, liberar, «el apoyo ve el incidente y no lo puede resolver», «la titular sigue igual», reporte.

**Commit:** `Varias patrullas por incidente: la titular no cambia y las de apoyo se suman en una tabla propia, ven el incidente y no lo cierran`.

### Task 2: Aviso al vecino por correo (opcional, sin relato)

**Modelo sugerido: Haiku.** Campo `correo` **opcional** + casilla `avisar_por_correo` en los dos formularios (dominio → `RegistrarDenunciaRequest::rules()`, paridad); `incidentes.reportante_correo` (cifrado con `EncryptedSeguro`, purga con `denuncia_conservacion_dias`); `app/Mail/AvisoAlVecino.php` (Mailable, cola `avisos`, texto: folio, estado nuevo, enlace a `/consultar`; **nunca** el relato ni la dirección); se dispara en `Despachador::confirmar()` y al pasar a `Resuelto`/`Cancelado` (listener sobre el evento de transición que ya exista: `grep -rn "IncidenteCambioDeEstado\|class Incidente.*Event" app/Events`); `Mail::fake()` en tests + un test de que el cuerpo no contiene el relato. Se degrada en silencio si `mail.mailer` es `log`/no configurado (P2), con un check de salud que ya avisa «ningún correo sale».

**Commit:** `El vecino puede pedir un correo al confirmarse y al cerrarse su aviso: folio y estado, nunca el relato`.

### Task 3: `/consultar` cuenta más: última actualización, motivo publicable y «agregar un dato»

**Modelo sugerido: Haiku.** `ConsultaDeFolioController::comoSeLeCuenta()` suma `actualizado_el` (`updated_at` del incidente) y `motivo` = `Desenlace::label()` cuando está resuelto, «Cerrado por la central» cuando cancelado (nunca `motivo_cancelacion`); formulario «Agregar un dato» (texto 500, `throttle:denuncia-ciudadana` por RUT + IP, mismo señuelo y testigo que la denuncia) que crea `IncidenteNota` con `origen = 'vecino'` (columna nueva) y la muestra en la ficha con una insignia «Del vecino»; máximo 3 por folio. Tests: motivo publicable correcto por estado, nunca la nota interna, límite de 3, throttle.

**Commit:** `Consultar dice cuando se actualizo y por que se cerro, en palabras publicables, y el vecino puede agregar un dato con su folio y su RUT`.

### Task 4: Comprobante imprimible

**Modelo sugerido: Haiku.** En el acuse de la denuncia (React y Blade): botón «Guardar comprobante» → `window.print()`; hoja `@media print` en `resources/css/publico.css` que deja solo folio, fecha, estado inicial y el enlace a `/consultar`, sin el relato. E2E: `page.emulateMedia({ media: 'print' })` y `expect(page.getByText(folio)).toBeVisible()` + que el relato no esté.

**Commit:** `Guardar comprobante del aviso con la impresion del navegador: folio, fecha y como consultarlo, sin el relato`.

---

## Cierre

Suite completa, Vitest, `publico-presupuesto` (los correos no tocan la página), E2E público; `CHANGELOG`; `docs/privacidad/decisiones-del-municipio.md` (correo del vecino: base, plazo, minimización); `docs/DESPLIEGUE.md` (P2 como prerrequisito de T2).
