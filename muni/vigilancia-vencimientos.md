# Vigilancia de vencimientos (Municipalidad de Graneros) — 2026-11-28

Dónde vive: `~/Dev/muni/vigilancia-vencimientos` (repo git local, 1 commit, sin remoto ni push). Componente solo muni: lista, estado y credencial propios. Nada de Hefesto.
Nota: no encontré la implementación de dev-96 para Hefesto (ni código ni timer); se siguió el estilo de los scripts de `~/Dev/scripts` (bash, avisar-telegram, systemd --user).

## Qué hace
- `vigilar-vencimientos.sh`: certificado TLS (`openssl s_client -servername`, timeout 12 s, `notAfter`) y registro del dominio (RDAP).
- Avisa a 30, 14 y 3 días; cada umbral una vez por dominio y por fecha de vencimiento (si el certificado se renueva, el estado se reinicia). Vencido: un aviso.
- Mensaje solo con dominio y días. El script rechaza mensajes con `://` o IP y entradas de la lista que sean IP o URL.
- Estado atómico (tmp + mv, flock) en `~/.local/state/muni-vencimientos/`. Si falla el envío a Telegram, no marca el umbral y reintenta al día siguiente; sale con error.
- Modo de fallo: segundo timer (12:00) con `--vigilante` alerta si el último éxito tiene más de 3 días (una alerta por día).
- Timers `systemd --user` activos: `muni-vencimientos.timer` (07:30) y `muni-vencimientos-vigilante.timer` (12:00); linger = yes. Instalar: `./instalar.sh` (corre bats antes).
- Tests: `bats tests/vigilar.bats`, 14 en verde (openssl, curl y avisar-telegram simulados).

## Dominios cubiertos (config/dominios.conf, con su origen)
TLS: municipalidadgraneros.cl, www, api-ferias, seguridad, analitica, ferias, vault (.municipalidadgraneros.cl) y graneros.cl. Hoy todos con certificado válido hasta ene 2027.
Registro: municipalidadgraneros.cl y graneros.cl.
Comentados (declarados en plataforma-graneros/.env.example pero que hoy no resuelven en DNS): licencias, discapacidad, feria, personas, acceso, sso.
Excluidos a propósito: muni-graneros.kraftdo.cl (dominio de Hefesto, aparece en un Caddyfile muni; decidir aparte) y munigraneros.cl (solo correo por defecto, no resuelve).

## Qué se mide y qué no
- Certificados: medible. Ojo: mide el certificado que sirve el borde (Cloudflare para la mayoría), no el del origen Caddy.
- Registro del dominio: NO medible hoy. `rdap.nic.cl` no resuelve en DNS desde este host y `.cl` no figura en el bootstrap RDAP de IANA. El script usa RDAP (plantilla `VENC_RDAP_URL`) y, sin dato, marca «sin dato de vencimiento» y advierte una vez por semana. Alternativa real: consultar la fecha en NIC Chile o con el registrador y llevarla a mano, o cuando exista un RDAP para .cl, solo cambiar `VENC_RDAP_URL`.
- Subdominios no tienen registro propio: solo TLS. Dominios de otros organismos (gob.cl) no se vigilan.
- Límites: si el usuario systemd o el host caen, ni el chequeo ni el vigilante corren (no hay monitoreo externo).

## Telegram (cambio de dev-2e)
Los avisos salen por `~/.local/bin/avisar-telegram` (credencial `~/.config/ci-xeon/telegram.env`, el chat de Cesar). No hay credencial propia ni copia del token; se borro el directorio vacio `~/.config/muni-vencimientos`. Para un bot propio de Graneros basta exportar `TELEGRAM_ENV=<ruta>` (el script no la lee ni la copia). Las unidades fijan `PATH` con `%h/.local/bin`. Corrida manual del servicio: `Result=success` (los dos servicios); enviaron las 2 advertencias «sin dato de vencimiento» de los registros.

## Revision
Plan sellado a posteriori (`.superpowers/minimax/vigilancia-vencimientos/`, ignorado por git; `base.txt` fijado al arbol vacio para que el diff cubra todo el repo). Cadena gemini,copilot,claude: gemini y copilot no respondieron, reviso Claude. Rondas 1-2: faltaban red-team-fuzzer y universal-pattern-detector (corridos, salida 0). Ronda 3 (CAMBIOS): PATH explicito en las unidades y no tragar stderr del aviso; corregidos con test. Ronda 4: **APROBADO** (16/16 bats). Limitacion: universal-pattern-detector analizo 0 archivos (solo mira el diff del ultimo commit), asi que esa salida no prueba nada sobre el script. Sin revision de sensible por otra casa (zona no sensible).

## Pendiente
1. Registro de los 2 dominios: sin fuente de vencimiento (RDAP de .cl inexistente); hoy solo advertencia semanal.
2. Activar en la lista los subdominios comentados cuando se publiquen.
3. Si Graneros tiene bot propio: exportar `TELEGRAM_ENV` en las unidades.
4. Primer aviso real de umbral aun no ocurrido (certificados vencen desde ene 2027); lo probado es el canal con las advertencias.
