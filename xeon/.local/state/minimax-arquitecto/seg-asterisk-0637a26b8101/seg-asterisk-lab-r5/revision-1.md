**Revisión ronda 1 — seg-asterisk-lab-r5**

La Tarea 1 cumple; la Tarea 2 tiene un defecto en el cutover que deja `local_net` sin aplicar.

Lo que contrasté:
- **Tarea 1.** El compose trae `cap_drop: ALL`, `no-new-privileges:true` e `init: true`, sin `cap_add`. El único `FROM` del Dockerfile lleva digest de 64 hex. Los tests h1 y h2 fallan en rojo por la razón correcta y pasan en verde (44/44).
- **Contenedor recreado.** `humo.sh:30` hace `up -d --build`, así que el `HUMO OK` corrió sobre el contenedor ya endurecido: Asterisk arranca sin capacidades.
- **Verificaciones.** Están los ocho bloques esperados por el plan, todos con «fin» y con el código de salida que corresponde; escáneres en 0 ALTO / 0 MEDIO.
- **Alcance.** El diff toca solo los cinco archivos de `infra/asterisk/`; sin secretos.

## Cambios

1. `infra/asterisk/CUTOVER_GTD.md:6-12` — el paso 3 manda editar `local_net` en `templates/pjsip.conf.tpl`, pero el paso 4 recrea con `up -d --force-recreate`, sin `--build`. Las plantillas se copian a la imagen (`Dockerfile:18`), así que el contenedor recreado sigue con `local_net=172.16.0.0/12`: justo el fallo de audio que la tarea debía prevenir. Además, el «Comprobar» con `pjsip show transport` está en el paso 3, antes de recrear, y mostraría el transporte viejo.
   Corrección exacta:
   - En el paso 4, el comando pasa a `docker compose -f infra/asterisk/docker-compose.asterisk.yml --env-file infra/asterisk/.env up -d --build --force-recreate`, con una frase que diga que `--build` es obligatorio porque las plantillas van dentro de la imagen.
   - Mover la comprobación (`pjsip show transport transport-udp` y la llamada con audio en ambos sentidos) a después del «Recrear»: al final del paso 4 o dentro del paso 5.
   - Volver a registrar la verificación de la Tarea 2 y las finales con `verificar.sh`.

## Observaciones (no bloquean)

- **Avisos del README sin contrastar.** `infra/asterisk/README.md:46-63`: no tengo acceso a red, así que los identificadores CVE/GHSA y la afirmación «Alpine 3.22 solo ofrece 20.11.1-r6» quedan como dato de MiniMax. El texto declara que no consultó asterisk.org, como pedía el plan. Conviene que la casa que confirme los verifique contra la fuente antes de publicar la rama.
- **Subida de versión fuera del runbook.** El README exige subir a ≥ 20.20.1 antes del cutover, pero `CUTOVER_GTD.md` no lo menciona. Al tocar el archivo por el ítem 1, vale agregar una línea de requisito previo que apunte a «Versiones y avisos».
- **Guarda de `cap_add` débil.** `infra/asterisk/tests/infra.bats:98-101`: pasaría con cualquier `#` cercano a cualquier ítem de lista en mayúsculas, incluido `- ALL`. Hoy no hay `cap_add`, así que no afecta; reforzarla el día que se agregue una capacidad.

VEREDICTO: CAMBIOS
