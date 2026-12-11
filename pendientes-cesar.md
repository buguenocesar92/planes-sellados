# Pendientes de César (actualizado 6-dic-2026)

> Lo mantiene el chat CEREBRO. Los secretos NUNCA se pegan en un chat: se cargan con `read -rsp` en tu terminal.

## 🔴 Desbloquean producción de Hefesto (hoy)
1. **Deploy keys en la enterprise** (destraba hefesto-registro): github.com/enterprises → tu enterprise → Policies → Repositories → Deploy keys → **Allowed**. Avísale a CEREBRO.
2. **Token de composer de Calify (COMPOSER_GH_TOKEN):** con Claude Chrome, crea un fine-grained «calify-isla-composer», owner Hefesto-spa, con los repos hefesto-laravel-* y hefesto-registro, Contents Read-only y 90 días. Cárgalo así:
   `read -rsp 'Token: ' T; echo; printf '%s\n' "$T" | (cd ~/Dev/personal/infra-contabo && git switch -q main && git pull -q && SOPS_AGE_KEY_FILE=~/.config/sops/age/infra-contabo.txt scripts/isla-secretos.sh --pegar --reemplazar calify COMPOSER_GH_TOKEN); unset T; cd ~/Dev`
3. **Secretos externos de Calify**, si dev-71 los pide (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY y CLOUDFLARED_TUNNEL_TOKEN): mismo comando, cambiando el nombre de la variable.
4. **Iniciar sesión en agy** (`agy` en tu terminal) y confirmarle los roles nuevos a dev-74 en su chat (setup-xeon). Así dev-74 puede arreglar Antigravity como revisor.

## 🟠 Muni
0. **Respaldos:** NO va R2 (decisión 6-dic). La copia externa queda en el notebook municipal y en 2027 pasa a un NAS propio. dev-9e verifica que el notebook se lleve las 14 islas y los assets.
5. **Contraseñas de los 4 super admin de inventario:** ya están en main (#52 fusionado). Para leerlas: `git -C ~/Dev/muni/secretos-graneros fetch -q origin main && git -C ~/Dev/muni/secretos-graneros show FETCH_HEAD:inventario/admin-inicial.enc.env | SOPS_AGE_KEY_FILE=~/.config/sops/age/keys.txt sops -d --input-type dotenv --output-type dotenv /dev/stdin | grep -v '^ADMIN_INICIAL'`
6. ~~venta-puestos, Firebase Rules Admin~~ HECHO el 6-dic. **Pendiente:** la cuenta firebase-adminsdk-fbsvc tiene 3 claves activas; revisar cuáles siguen en uso y borrar las demás (deja la que está en el secreto FIREBASE_SERVICE_ACCOUNT de GitHub).
7. **Publicar laravel-muni-mfa 1.26.4:** los comandos están en el chat de CEREBRO, en el worktree ~/ai-worktrees/mfa-ui-024.
8. **Reiniciar la sesión de dev-11** (plane-graneros) con `/exit` y `claude --continue`, para que tome la cuenta nueva de Claude.
9. **Ley 21.719 (seguridad e inventario):** designar a la persona PRIVACIDAD_DELEGADO y que Jurídica valide las finalidades del RAT.

- **⚠️ Planilla con contraseñas en texto plano** («capeta compartida/INFORMATICA GRANEROS.xlsx»: 227 correos, 115 AnyDesk, 8 de reloj control y 33 wifi). Ya la dejé con permisos 600. Pásalas a la bóveda municipal, rota las críticas (AnyDesk y reloj control primero, después wifi y correos) y borra la planilla con `shred -u`. Revisa también si existen copias en Drive o en el OneDrive municipal.

## 🟡 Revisión y aprobación
10. **Capturas del cotizador #9** en ~/Dev/reports/personal/cotizador-hardware-servicios-capturas/: OK o cambios.
11. **Modo oscuro del panel del portal (#51):** verlo y dar el OK.
12. **Textos legales del portal:** aprobarlos en el panel cuando CEREBRO avise «listo para aprobar».
13. **Calify PWA (calify-fit #10):** revisar las pantallas nuevas antes de fusionar, porque fusionar publica en Cloudflare Pages. CEREBRO pasa la URL o las capturas.
14. **Abogado:** consultar los 3 puntos del portal (Ley 19.496 para pymes, limitación de responsabilidad, transferencias internacionales). Mientras tanto, el registro sigue cerrado.

- **hefesto-laravel-ui #19:** leer el texto de procedencia y la declaración de titularidad antes de fusionar (lo pide el PR).

## 🔵 Seguridad y limpieza
15. **Revocar** el token de Cloudflare `muni-dns-www` (estuvo expuesto en el chat) y borrar `~/.config/cloudflare/muni-dns.token`.
16. **GitHub:** revisar en settings/keys si hay una «hermes_despliegue» y borrarla (también en la cuenta muni-graneros). Revocar el token de Hermes de muni-graneros.
17. **MiniMax:** resetear la «M Plan API Key» cuando Hermes esté desinstalado y actualizar ~/.config/minimax/api-key.
18. **Hermes:** correr los dos comandos (simulación y aplicación) cuando CEREBRO los mande.
19. **Hookify cd-relative-read:** decidir si se afina, porque bloquea `gh pr create --head rama/…` cuando hay un `cd` antes.
20. **Ramas sueltas:** infra-contabo `bugfix/ci-lint-y-bats` y `fix/token-hermes-hefesto-spa`, y hefesto-scaffold `feature/cotizaciones-pos-spec`: decidir si se borran.

24. **Hefesto Bolsillo:** conseguir el token de la API de la CNE (energiaabierta.cne.cl) y un número de WhatsApp Business con la app de Meta verificada.

## 📅 Agenda
- **10-dic 09:37:** vuelve la cuota de Codex. **10-dic 13:00:** vuelve sonnet en la cuenta anterior.
- **12-dic:** CVE de uptime-kuma de plataforma (aviso por Telegram a las 09:00).
- **~8-dic 19:40:** se reinicia la cuota individual de Gemini.

## 🟣 Decisiones nuevas (6-dic tarde)
21. **Abrir código:** licencias aprobadas (Apache-2.0 para paquetes, MIT para utilidades, AGPL+CLA puntual, scaffold cerrado). mfa se reescribe en sala limpia. Te muestro cada repo antes de hacerlo público.
22. **CAS:** proyecto cancelado (solo se usarán sus SP para la API de pagos de Graneros). Igual conviene saber cómo se clonó caschile-test: dev-9e verifica hoy, solo con conteos, que no tenga claves ni RUT reales.
23. **Plazo ARCOP:** que Jurídica confirme si son 30 días corridos (Ley 21.719) o 15 hábiles. Por ahora el valor queda igual y solo se hace configurable.

## 🟠 Graneros: decisiones para los planes de respaldo (7-dic)
- **Fin de las ferias:** avisar, y en ese momento dar la `FECHA_QR` hasta la que vale la clave QR anterior.
- **Rotación de ferias:** correr el paso R3-bis con tu clave age real (ensayo de la reversa) antes de rotar.
- **`secretos-graneros`:** decidir si se reescribe su historial. El plan propone que no.
- **Control-acceso:** ensayar una vez la reversa del volcado cifrado con tu clave, contra una base descartable.
- **Volcado previo:** decidir si sale del VPS (sería un plan hermano en plataforma).

- **Ferias, Molino zona no numerada:** convertir los 20 puestos extra (13-32) en puestos normales y subir el sector a 32. dev-24 deja preparado el script (slug migrar-extras-a-base), con simulación primero. Se corre cuando avises el fin de la feria.
