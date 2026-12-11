César, 30-nov (vía coordinador dev-ec): integración del 1511 (Seguridad Pública de Graneros) con la Sala de operaciones.
Entidad: MUNI. Repo: muni-graneros/seguridad-graneros. Dueño: dev-8b. Prioridad: después del release Filament+/consultar
y del carril de privacidad (pin manual); la fase 4 (laboratorio Asterisk) arranca YA en paralelo porque no toca la app.

Decisiones de César (30-nov, confirmadas):
1. Enrutamiento LOCAL en Asterisk con un horario sincronizado desde Laravel cada minuto. Usa el último bueno y, sin
   archivo, el anexo de sala. Laravel NO está en el camino de la llamada: solo screen-pop y registro.
2. Grabación APAGADA por defecto (`grabar_llamadas=false`) hasta que Jurídica valide el aviso, la base de licitud y
   el plazo de conservación (Ley 21.719).
3. Laboratorio Asterisk primero, en el Xeon, mientras se obtiene el troncal SIP de GTD (IP fija + VLAN de voz).

Correcciones al texto original: MariaDB (json, no jsonb); la Sala es /consola/sala en Inertia+React+TS (Echo en React,
tipos desde Data classes, sin Eloquent crudo); PHP ^8.4; el modal «Registrar incidente» ya está en construcción y el
screen-pop se engancha a él (no duplicar); «Pedir ubicación» reutiliza lo existente (carril C).

Seguridad obligatoria:
- Asterisk sin puertos públicos: lab en 127.0.0.1 o la IP Tailscale del Xeon; en producción, solo la VLAN de voz.
- Solo el SBC de GTD vía identify + ACL. Claves largas por .env y fail2ban.
- SIN salida internacional ni a números de pago en el dialplan.
- HMAC: X-Timestamp ±60 s, hash_equals, nonce anti-replay en caché, CIDR, throttle.
- El hook de eventos va en segundo plano: nunca bloquea ni retrasa la marcación.
- Broadcast por el canal privado de la sala, autorizado por rol, con test de IDOR.
- Grabaciones (cuando se habiliten) en disco privado de la app; reproducción con permiso y bitácora.
- Cero secretos en el repo (.env.example solo con nombres).

Archivos (plan sellado por fase, TDD; revisión Fable + Antigravity [ARQ_GEMINI_MUNI=1], Opus si no hay):
F1 datos: migración llamadas_1511 (ULID, call_id único, telefono_origen indexado, estado, destino_enrutado,
   incidente_id nullOnDelete, tiempos, duracion, grabacion_path, metadata json); Models/Llamada1511 + relación en
   Incidente; Enums EstadoLlamada1511 y ModoEnrutamiento1511; Support/TelefonoChileno (E.164); ajustes «Telefonía
   1511 y guardias» con el mismo mecanismo que TelefonoDeEmergencia, con auditoría; config/telefonia.php.
F2 API: Middleware VerifyTelefoniaHmac; Api/Telefonia1511Controller (GET horario, POST evento, POST finalizar);
   Actions RegistrarEventoDeLlamada e HistorialDelNumero; Events Llamada1511Recibida (una vez por call_id con
   Cache::lock) y Llamada1511Finalizada; Data Llamada1511Data e HistorialDeNumeroData.
F3 Sala (React): hook useLlamadas1511; TarjetaLlamada1511 (activa/derivada, avisos previos, «Copiar dirección
   anterior», «Pedir ubicación»); BarraLlamadaEntrante (no interrumpe un modal abierto); prellenado del modal y
   vínculo incidente_id con bitácora. PARADA con César con capturas antes de integrar.
F4 infra/asterisk/: docker-compose.asterisk.yml, Dockerfile (asterisk+pjsip+curl+jq+openssl+gettext), entrypoint.sh
   (envsubst); templates/pjsip.conf.tpl (anexos 101 sala, 102 guardia lab, 999 vecino lab, gtd-trunk con identify);
   templates/extensions.conf.tpl (from-lab y from-gtd → sub-procesar-1511; decisión local; failover a los 20 s;
   h → finalizar); scripts/asterisk-hook.sh (firma openssl, en segundo plano); scripts/sincronizar-horario.sh;
   CUTOVER_GTD.md (4 pasos: GTD_* en .env + recrear el contenedor).
F5 pruebas: Pest (firma/timestamp/replay → 401, idempotencia, enrutamiento por hora/día America/Santiago + modos
   forzados, historial, vínculo con el incidente, IDOR del canal); `php artisan telefonia:simular-llamada`; guía de 3
   líneas para Linphone/MicroSIP (999 marca 1511 y 101 contesta). Para F4, prueba de humo con sipp o con dos
   softphones, por carga-segura.

Pendiente de terceros: GTD (troncal SIP, IP del SBC, DID, salida a móviles con el número original), Jurídica
(grabación), César (número de guardia nocturna).
