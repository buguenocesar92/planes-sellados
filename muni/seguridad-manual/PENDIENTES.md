# Pendientes del manual de Seguridad Graneros (borrador 1.1)

## 1. Marcadores de captura

Formato: `[CAPTURA: captura-N.webp — qué muestra]`, donde N es el número de fila de `seguridad-manual-prep/capturas-necesarias.md`. Para reemplazar: buscar el marcador y sustituirlo por `![Leyenda](img/captura-N.webp)`.

- 118 marcadores en el manual, 117 capturas distintas. La N.º 46 aparece dos veces (secciones 1.1 y 6.1).
- Faltan por tomar las 117 (ninguna existe aún). Son las filas 1 a 120 de la lista, **excepto 72, 73 y 74** (transcripción en vivo, F5b): se omitieron a propósito porque esa función está apagada en producción y el manual solo la menciona como «función no habilitada».
- Capturas que dependen del release 2: 1, 2, 10, 22, 30 (código y QR), 33, 35, 52 a 55, 93, 94, 113.
- Capturas que dependen del release 3 (telefonía): 66 a 71, 75 (esta última con duda, ver punto 2).
- Capturas con estado de interruptor por confirmar: 12, 38 a 43 (`pwa-del-vecino`), 25 (`denuncia-en-react`), 88 (`grabacion-de-terreno`).

## 2. Marcadores [POR CONFIRMAR] (14)

| # | Sección | Qué falta confirmar |
|---|---|---|
| 1 | 1.4 | Estado de `pwa-del-vecino` y `denuncia-en-react` en producción (al 30-nov figuraban apagados). |
| 2 | 2.2 | Que la guía de instalación vigente coincida con los pasos de `/instalar` (el catálogo la marca release 2 «confirmar»). |
| 3 | 3.3 | Nombre exacto de los botones del panel del catálogo de actualizaciones (no está en el repo). |
| 4 | 3.4 | Qué datos del teléfono guarda el catálogo (el catálogo funcional no lo dice). |
| 5 | 3.5 | Texto definitivo sobre cómo se despliega una versión (resumen escrito de forma general). |
| 6 | 3.6 | Qué significan «release 2», «release 3», «F5b» y «3b» para la dirección (supuesto del catálogo). |
| 7 | 5.1 | Texto legal del pie público: hoy dice «se tratan según la Ley 21.719» y debe corregirse. |
| 8 | 6.5 | Texto de aviso al informante: provisional, pendiente de validación jurídica. |
| 9 | 7.6 | Modo laboratorio: disponibilidad (3b), cómo se enciende y qué texto muestra. |
| 10 | 7.7 | Plazo de 180 días de purga de llamadas: figura como propuesto. |
| 11 | 8.5 | Pasos de la lectura de patente por foto (PAT-15 no está detallada en el catálogo). |
| 12 | 9.4 | Persona encargada de Gestión de riesgo (la Municipalidad debe indicarla; Ley 21.364). |
| 13 | 13.2 | Tabla de plazos de conservación por tipo de dato. |
| 14 | Anexo C | Qué servicio corresponde a 132 y 134 (el catálogo nombra los números pero no su servicio; se usaron los nacionales usuales). |

## 3. Discrepancias entre el catálogo y el código

Verificadas en `~/ai-worktrees/seg-e2e-develop` (release 2) y `~/ai-worktrees/seg-telefonia` (release 3):

- **Botón «Registrar».** Confirmado en `BarraDeSala.tsx`: botón rojo con texto «Registrar» (visible solo con el permiso `create_incidente`), tecla I; abre el modal titulado «Registrar incidente» (`ModalDeRegistro.tsx`), cuyo botón de envío también dice «Registrar» y existe «Registrar y asignar» (solo con permiso de despachar). Sin discrepancia.
- **Franja del 1511.** En `BarraLlamadaEntrante.tsx` el botón se llama «Registrar desde esta llamada», no solo «Registrar». El manual usa el nombre completo. Si el dueño pidió que diga «Registrar», es un cambio de código. Confirmado también el texto «Sonando · Llamada entrante al 1511 · … · Número oculto».
- **Telefonía en otra rama.** La franja existe en el worktree `seg-telefonia`, no en `seg-e2e-develop`: coincide con «release 3» pero no está en la rama de release 2.
- No se verificó en el código el resto de mensajes del catálogo (se tomaron tal cual de él).
- Textos de la Ley 21.719 afirmados como vigentes en el sitio público: ver `seguridad-manual-prep/textos-ley-a-corregir.md`. El manual usa solo la fórmula correcta.

## 4. Limitaciones del generador y del borrador

- El generador solo incluye subíndices (nivel 3) en el PDF si hay 60 o menos encabezados `###`. El índice propuesto tenía unos 85; se dejaron 60 como `###` y 21 subsecciones menores (3.4, 3.5, 4.4, 5.6, 6.3, 6.6, 7.7, 1.4, 13.1, 13.2, las de «Cómo leer este manual», las de la sección 10 y las de la sección 12) pasaron a título en negrita. Por eso el índice salta algunos números (por ejemplo 3.3 a 3.6). Para tenerlas todas hay que modificar el umbral del generador o aceptar índice solo de nivel 2; no se tocó el generador.
- La numeración de capturas usa la fila de `capturas-necesarias.md`.
- No hay manuales por rol separados: el Anexo E solo da rutas de lectura.
- Tampoco se revisó con el dueño la sección 12 (lo que el sistema hace solo) ni los anexos A a D, escritos a partir del catálogo.
