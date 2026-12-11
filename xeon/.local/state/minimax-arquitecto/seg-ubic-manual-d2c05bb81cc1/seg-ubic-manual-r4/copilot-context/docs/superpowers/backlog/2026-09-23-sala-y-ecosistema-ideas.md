# Backlog de la sala y del ecosistema de seguridad — 2026-09-23

Todo lo que se pidió o se propuso en la sesión del 2026-09-23, para que no se pierda nada.
Estado: ✅ hecho y commiteado · 🔨 aprobado, en curso · ❓ necesita decisión de César · 💡 propuesta.

## Hecho en esta sesión (rama fase4-completar, sin push)

- ✅ Mapa en OSM, íconos por tipo (más grandes), agrupación de apilados, encuadre, foco a la tarjeta.
- ✅ Capas como Filament: en vivo con rastro de 30 min, recorrido con reproducción (1×/4×/16×,
  deslizador, línea de tiempo), calor con filtros, cobertura, seguir móvil, «sólo ese», sin ubicar,
  posición vieja translúcida, leyenda honesta. Lógica compartida con Filament (`DatosDelMapa`).
- ✅ Búsqueda, filtros y orden (prioridad, antigüedad, cercanía a patrulla) en cola, tablero y mapa;
  «Patrullas cercanas» en cada tarjeta; el pánico nunca se esconde.
- ✅ Alertas de SLA: por vencer, vencido (recordatorio cada 2 min), pánico con sirena; «Ver» /
  «Enterado»; título de la pestaña; aviso del escritorio; silenciar.
- ✅ Permisos: casillas en Roles, una sola puerta (`access_panel_admin`), admin ve todo, menú
  filtrado, enlaces panel ↔ consola, `ver_capas_del_mapa`.
- ✅ Datos de demo realistas (sólo BD local; script en el scratchpad de la sesión).

## Aprobado, en curso (spec 2026-09-23-sala-permisos-cola-llegada)

1. 🔨 Filtro de fechas por calendario (desde/hasta) en calor, cobertura y lista de recorridos.
2. 🔨 Tiempo estimado de llegada (OSRM) en tarjeta, mapa y modal de asignación.
3. 🔨 Cola por patrulla: ver ocupadas («ocupada en X, se libera en ~N min»), encolar, despacho
   automático al liberarse. Migración con SQL de revisión.
4. 🔨 Llegada al vecino en `/consultar` (rango, sin posición del móvil) + correo con consentimiento.
5. 🔨 Pánico reforzado en la sala: franja roja fija + sirena repetida hasta «Enterado».

## Necesitan decisión de César

6. ❓ **Pánico en el APK**: avisar con sonido y vibración a las patrullas cercanas cuando un
   compañero aprieta pánico. Toca `resources/app-terreno`, que otra sesión tiene con cambios sin
   commitear: coordinar antes.
7. ❓ **PWA del vecino** (reemplaza a un APK ciudadano porque no hay licencia de tienda): denuncia,
   seguimiento del caso, alertas con sonido, ubicación, botón de ayuda.
   - Recomendación: **NO mostrar la posición exacta de la patrulla**, sino «en camino, a ~X min»
     y, como mucho, una distancia redondeada. Mostrar el móvil en vivo le sirve a quien quiere
     evitarlo o emboscarlo, y es dato de un funcionario (Ley 21.719).
   - Va por el flujo obligatorio: brainstorming → spec → v0 → revisión de César → Inertia + React.
   - Choca con la decisión de la Fase 3 de retirar la PWA de terreno: esta sería otra, la del
     vecino, sin sesión de funcionario.
8. ❓ **Botón de pánico ciudadano** («una persona aprieta el botón de pánico»): depende de la PWA del
   vecino. Riesgo de abuso (falsas alarmas); requiere antiabuso sin CAPTCHA de terceros.
9. ❓ **Completar el APK del patrullero** «con todas las funcionalidades posibles»: hace falta un
   inventario de lo que tiene hoy vs. lo que falta antes de proponer.
10. ❓ **MDM self-hosted** para instalar y actualizar los APK sin tienda. Candidato: Headwind MDM
    (open source, se instala en un VPS propio; modo kiosko, actualización silenciosa, borrado
    remoto). Alternativa liviana: repositorio F-Droid propio + actualizador dentro del APK. Hay que
    decidir el VPS (AncondaWeb, municipal) y si los teléfonos son de la Muni (dispositivos
    corporativos) o personales (BYOD cambia todo por privacidad).
11. ❓ **Cierre del incidente con doble check**: el patrullero marca «resuelto» en el APK, el operador
    lo confirma en la sala y, opcionalmente, el vecino confirma en `/consultar` o en la PWA si se
    resolvió, con una calificación y un comentario de felicitación.
    - La felicitación va al turno o móvil (la ve Jefatura), sin nombres del patrullero al vecino.
    - Los comentarios se moderan antes de mostrarse.
12. ❓ **Varios operadores en la sala**: «tomar» un incidente (queda a mi nombre y los demás ven quién
    lo atiende), reparto por sector o por tipo, carga por operador para el supervisor, y avisos que
    suenan sólo al responsable (más un respaldo si nadie lo toma en N min). La presencia en la sala
    ya existe.
13. ❓ **Login único**: hoy hay dos pantallas (`/login` y `/admin/login`); el MFA ya es uno
    (`/verificar-mfa`). Unificar en una y que `homePath()` redirija por rol. La sala sólo recibe a
    operador y supervisor con `consola-react` encendido (hoy apagado).

## Propuestas de mejora

14. 💡 Asignar con un clic desde «Patrullas cercanas» y desde la ficha del mapa (mismo modal).
15. 💡 Sugerir la patrulla por tiempo real de llegada (OSRM), no sólo por distancia.
16. 💡 Aviso «patrulla detenida hace N min» / «sin reportar posición hace N min».
17. 💡 Traspaso de turno: nota de novedades fija entre operadores.
18. 💡 Informe del turno para Jefatura: tiempos de respuesta, vencidos por franja, por tipo.
19. 💡 Plantillas de cierre por tipo de incidente.
20. 💡 Rombo de un incidente vencido latiendo también en el mapa.
21. 💡 Leyenda de íconos del mapa (qué significa cada uno).
22. 💡 Enlace al panel también en la barra de la sala (hoy sólo en el Marco).
22b. 💡 Transcripción de audios: hoy se ve SÓLO en el panel Filament, ficha del incidente
    (`EditIncidente` → widget «Cronología de audio»), con `widget_cronologia_de_audio` para saber
    que hay audio y `escuchar_audio_de_terreno` para oírlo y leerlo. La sala no la muestra a
    propósito. Propuesta: en la tarjeta de la sala, sólo un indicador «🎙 hay audio» con enlace a
    esa ficha. La grabación nace apagada (`grabacion-de-terreno`), así que hoy no hay audios.
23. 💡 Guardar el escenario de demo como comando o seeder sólo local (hoy vive en el scratchpad y se
    pierde con la sesión).

## Ideas por plataforma (ronda 2, 2026-09-23)

Pedido de César: «piensa en más ideas para todas las plataformas y anótalas todas». Cada una lleva
su límite si toca datos personales o seguridad del funcionario.

### Consola · sala de operaciones
- 🔨 **Ficha del incidente en un modal** al pulsar un ícono del mapa o una tarjeta: datos, relato
  completo, fotos del vecino y del terreno, «datos agregados» por el vecino desde `/consultar`,
  historial con horas y patrulla. Límite: nada del reportante (ni nombre, RUT, teléfono o correo),
  fotos por la ruta privada con la copia difuminada si existe, y cada apertura en la bitácora.
- 💡 Vista «muro» para una segunda pantalla o TV de la central: mapa grande, contadores y pánicos,
  sin botones, que se refresca sola.
- 💡 Modo noche de la central: tema oscuro de bajo brillo y sonidos más suaves de 00 a 07 h.
- 💡 Atajos para despachar sin mouse: `A` y después `1`, `2` o `3` para elegir la patrulla sugerida.
- 💡 Fusionar duplicados: dos avisos del mismo hecho (misma zona, mismo tipo, minutos de diferencia)
  se sugieren como uno solo, con un botón para unirlos.
- 💡 Plantillas de mensaje a la patrulla («acérquese con precaución», «apoyo en camino»).
- 💡 Chat operador ↔ patrulla por incidente (texto corto, con acuse), guardado en la bitácora.
- 💡 Radio de alerta: dibujar un círculo en el mapa, ver quién está dentro y avisarles a todos.
- 💡 Geocercas: aviso si una patrulla sale de la comuna o entra a una zona marcada (colegios a la
  hora de salida, ferias).
- 💡 Historial de la dirección: al abrir un incidente, cuántos hubo antes en esa cuadra (reincidencia).
- 💡 Semáforo de carga: incidentes abiertos por patrulla disponible, con un aviso de «saturación»
  para pedir refuerzo.
- 💡 Reproducir un incidente completo (no sólo un turno): quién salió, por dónde fue, cuándo llegó.
- 💡 Exportar el recorrido de un turno o de un incidente como PDF para un sumario (queda en la
  bitácora: dato personal del funcionario).
- 💡 Pantalla «Mi turno» del operador: lo que tomé, lo que cerré y lo que dejé pendiente al salir.

### APK del patrullero
- 💡 Pánico con sonido y vibración para las patrullas cercanas (ver el ítem 6), con su posición y un
  botón «voy en apoyo».
- 💡 Navegación hasta el incidente abriendo Google Maps u OsmAnd con el destino, sin compartir nada.
- 💡 Tarjeta del incidente asignado con tiempo estimado, relato, fotos del vecino y «Llegué» /
  «Resuelto» con la nota de cierre.
- 💡 Cola visible: «después de este tienes 2 en cola».
- 💡 Checklist de salida de turno (combustible, inventario, estado del móvil) con foto del tablero.
- 💡 Modo sin señal: lo que se hizo sin cobertura se sincroniza después (la cola ya existe para la
  posición; extenderla a acciones).
- 💡 Dictado por voz para el relato de cierre (la transcripción ya existe para el audio).
- 💡 Escaneo de patente por foto con confirmación humana (Fase 4.9, detrás de su interruptor).
- 💡 Botón «necesito apoyo» (menos que pánico): pide refuerzo sin disparar la sirena de la central.
- 💡 Modo manos libres: botones grandes y lectura en voz alta del incidente asignado mientras maneja.
- 💡 Aviso de batería baja o GPS apagado a la central, antes de que el móvil «desaparezca».

### PWA del vecino
- ❓ Denuncia con foto, ubicación por GPS y marca en el mapa, en tres pasos y con lectura fácil.
- 💡 Seguimiento del caso con notificaciones: recibido, en camino (a ~X min, nunca la posición
  exacta), resuelto.
- 💡 Confirmar «se resolvió / no se resolvió», calificar y felicitar (ver el ítem 11).
- 💡 Botón de ayuda urgente con antiabuso sin CAPTCHA de terceros (límite por dispositivo y RUT,
  confirmación de dos pasos, y llamada al 133 si es una emergencia real).
- 💡 Alertas por sector: cortes de calle, operativos, recomendaciones (suscripción opcional).
- 💡 «Mis denuncias» sin crear cuenta: un enlace mágico al correo o un código por folio.
- 💡 Accesible y liviana: funciona en teléfonos viejos, con datos móviles y con lector de pantalla
  (Decreto 1/2015, WCAG 2.2 AA).
- 💡 Idioma sencillo y, si la Muni lo pide, criollo haitiano (hay comunidad en la comuna; validarlo
  con la Dirección).

### Web del vecino (landing, `/denuncia`, `/consultar`)
- 💡 Página de estadísticas públicas agregadas (mapa de calor por sector sin puntos exactos,
  tiempos promedio de respuesta): transparencia sin datos personales.
- 💡 `/consultar` con la línea de tiempo del caso y el tiempo estimado (ver el ítem 10).
- 💡 Denuncia anónima de verdad: sin RUT, con un código para seguirla (hoy la consulta pide RUT).
- 💡 Preguntas frecuentes: qué atiende Seguridad Municipal y qué va a Carabineros o la PDI, para
  derivar bien.
- 💡 Encuesta de satisfacción opcional al cerrar el caso.

### Panel Filament (administración y jefatura)
- 💡 Tablero de gestión para Jefatura: tiempos de respuesta por franja, tipo y sector, y
  cumplimiento del SLA por mes.
- 💡 Informe mensual automático en PDF para el Concejo o la Dirección (agregado, sin datos
  personales).
- 💡 Gestión de flota: mantenciones, kilometraje, alertas de revisión técnica y seguro.
- 💡 Planificación de turnos y rondas por sector según el mapa de calor (dónde y a qué hora).
- 💡 Moderación de felicitaciones y comentarios de vecinos antes de mostrarlos.
- 💡 Auditoría legible: «quién vio qué» (recorridos, fotos originales, audios), con filtro por
  funcionario (Ley 21.719).
- 💡 Catálogo de tipos de incidente con su prioridad por defecto, SLA propio y protocolo.
- 💡 Gestión de dispositivos (si se monta el MDM): qué teléfono tiene cada patrullero, su versión del
  APK y su última conexión.

### Transversal e infraestructura
- ❓ MDM self-hosted (ver el ítem 10).
- 💡 Pruebas de carga de Reverb con N operadores y M patrullas reportando cada 15 s.
- 💡 Modo contingencia: si Reverb cae, la sala sigue por consulta periódica (hoy reconcilia al
  volver; hacerlo explícito y avisarlo).
- 💡 Respaldo de las teselas OSM (o las propias de la Fase 4.3) por si OSM no responde.
- 💡 Observabilidad de la sala: cuántas alertas sin «Enterado», tiempo medio hasta el enterado.
- 💡 Simulador de turno (el script de demo, convertido en un comando sólo local) para capacitar
  operadores sin datos reales.

## Territorio, identidad y fotos del vecino (2026-09-23, tarde)

- ✅ Denuncia sólo dentro del límite REAL de Graneros (OSM nivel 8, `resources/geo/graneros-limite.json`)
  y línea roja en la sala, el panel y la denuncia (d2f2f4e). Antes el «fuera de la comuna» era un
  rectángulo que aceptaba Rancagua.
- 💡 Línea roja también en el mapa del APK, si lo tiene (`resources/app-terreno`: coordinar con la
  otra sesión).
- ❓ «Validar que el vecino sea de la comuna por su GPS»: NO recomendado. Se valida el lugar del
  hecho, no el de quien denuncia: un visitante o quien denuncia por un familiar debe poder hacerlo,
  el GPS no prueba residencia y se falsifica, y pedirlo sin necesidad choca con la minimización.
- ❓ «Persona real con RUT válido»: el RUT ya se exige y se valida su dígito verificador
  (`RutValido`). Validar que el RUT sea de quien escribe exige **ClaveÚnica** (convenio con Gobierno
  Digital). Decisión de César; afecta a la PWA del vecino.
- 🔨 Ficha del incidente en modal (sala). Revisión 2026-09-23: **los vecinos hoy NO pueden subir
  fotos** (la denuncia no tiene campo de archivo). Lo que existe:
  - las notas de texto del vecino desde `/consultar` (`Incidente::notasDelVecino()`);
  - la foto de cierre de la patrulla (`foto_cierre_path`);
  - las fotos de los procedimientos (`ProcedimientoFoto`, con copia difuminada si está encendida);
  - el historial en `activity('despacho')`.

  La ficha usa eso (DTO nuevo `FichaDeIncidenteData`, con claves cerradas y test, y registro de cada
  apertura). Las fotos se sirven con `fotos.ver`, que ya aplica el permiso, usa la copia difuminada y
  funciona con la CSP de la consola.
- ❓ Fotos del vecino en la denuncia: feature nueva en la superficie más expuesta. Necesita tabla,
  subida por `FotoDeTerreno::escribir` (quita EXIF), carpeta en `CARPETAS`, regla de purga,
  antiabuso y límite de tamaño, y revisión de privacidad (caras de terceros, menores).

## Deuda y verificaciones pendientes

24. Verificación visual en navegador: capturas escritorio/móvil × claro/oscuro. El MFA local no dejó
    entrar a Playwright (se activó el límite de intentos).
25. Contraprueba de la auditoría del recorrido: la bloqueó el clasificador de permisos.
26. Borrar `.playwright-mcp/` de la raíz del repo (y agregarla a `.gitignore`).
27. Los incidentes de E2E se modificaron en la BD local: resembrar si algún E2E falla.
28. Cambios ajenos sin commitear en el working tree (terreno, denuncia, custodia de fotos): otra sesión.
29. Nada está pusheado: push y merge sólo cuando César lo pida.
