cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-06T18:02:34-03:00 contexto: git archive HEAD 37d0592 + .superpowers/minimax/pr10-copilot-cambios/plan.md
---
1. **[FONDO]** El plan afirma que el 429 llegará con `Retry-After` expuesto en producción (`.superpowers/minimax/pr10-copilot-cambios/plan.md:13`), pero `backend-kit/config/cors.php:27-29` tiene `exposed_headers` vacío. Corregir el diagnóstico y modificar esa configuración para incluir `ETag` y `Retry-After`, o dejar explícitamente que el fallback no puede recuperar el tiempo exacto.

2. **[FONDO]** La prueba de contraseña no cubre todos los registros posibles (`.superpowers/minimax/pr10-copilot-cambios/plan.md:562-574`): excluye el `body` de `server.gatewayLog` y solo inspecciona `localStorage`/`sessionStorage`. Una implementación podría guardar o registrar la contraseña en el body del gateway, IndexedDB o caché y pasar la prueba. Corregirla para revisar también `e.body` de ambos logs y los almacenamientos relevantes de IndexedDB/caché.

3. **[FONDO]** No hay prueba de aceptación del caso `422` de API con marca previa, pese a exigir que confirme que la cuenta sigue viva (`.superpowers/minimax/pr10-copilot-cambios/plan.md:20,264-278,360`). Una implementación que conserve o borre la marca ante cualquier 422 podría pasar. Añadir casos 422 y exigir JSON `success:false`, `code` string y `code !== gateway_session_mismatch`.

4. **[FONDO]** El plan exige leer la actividad del dispositivo remoto cuando “hoy ya había actividad” (`.superpowers/minimax/pr10-copilot-cambios/plan.md:629-632`), pero también exige que, con el panel ya en hoy, no se lea el almacén (`:645-650`). La letra permite sobrescribir actividad remota ya persistida con el total del panel local. Corregir el contrato: si el panel ya está en hoy, leer y resolver contra el almacén salvo que exista una garantía adicional de que el panel está sincronizado; cambiar o retirar esa prueba de “no lee”.

5. **[FONDO]** Las decisiones iniciales dicen que 429/5xx limpian la marca (`.superpowers/minimax/pr10-copilot-cambios/plan.md:17`), mientras la decisión precisa conserva la marca ante 429/5xx si hubo un intento sin confirmar (`:20`). Esto puede producir dos implementaciones incompatibles. Redactar la primera decisión solo para éxito y 403/422 de API cuando confirman vida de la cuenta, dejando 429/5xx explícitamente ambiguos.

CRITICA: OBJECIONES
--- rc=0
