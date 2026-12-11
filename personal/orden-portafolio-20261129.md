César, 29-nov noche (vía dev-ec). Entidad: PERSONAL (marca personal de César; cuenta buguenocesar92). Repo:
~/Dev/personal/portafolio (Astro, público, ya despliega a Cloudflare Pages con repository_dispatch y secretos de un
«Hefesto CMS»: LEE PRIMERO docs/ y el handoff maestro del 29-oct; no rehagas lo que ya está decidido).
Arquitecto Fable 5.2; flujo superpowers:brainstorming → spec → plan sellado → construcción → revisión. Worktrees en
~/ai-worktrees. Lo pesado por ~/bin/carga-segura. Pantallas nuevas: parada con César antes de integrar.

Objetivo de César:
1. Backend del portafolio en Laravel + Filament SOLO TRAS VPN (Tailscale/WireGuard; César es el único usuario, MFA).
   El sitio Astro sigue estático en Cloudflare: el CI (runner del Xeon dentro de la red) lee el contenido del backend
   por la VPN y despliega. Sin API pública si no hace falta; si hace falta, solo lectura y detrás de Cloudflare Tunnel.
2. Contenido dinámico: proyectos, publicaciones, medios, casos, CV; editable en Filament.
3. Publicación automática en redes desde el backend: LinkedIn (perfil personal, API «Share on LinkedIn» con OAuth,
   permiso w_member_social) e Instagram (cuenta profesional ligada a una Página de Facebook, Graph API de publicación de
   contenido, incluye Reels). Verifica la documentación oficial vigente de ambas APIs antes de diseñar (context7/web) y
   anota límites y revisión de apps. Cola con programación; por omisión cada publicación pide UN clic de aprobación en
   Filament (modo totalmente automático configurable por canal).
4. Generación del contenido: desde repos/releases/CHANGELOG y hitos, un borrador con IA (texto y titulares, en español
   e inglés), imágenes y capturas con Playwright, GIF del sistema funcionando y video con un motor de demos.
5. Skill de Claude Code + servidor MCP (lectura de la cola, sugerencias «qué publicar esta semana», crear borradores)
   para que Claude le proponga a César qué publicar.
Reglas duras:
- NUNCA publicar pantallas, datos ni videos de sistemas de la Municipalidad de Graneros ni de clientes sin autorización
  escrita: solo datos de demostración. Filtro obligatorio antes de publicar (marcas, RUT, correos, IPs, hostnames).
- demo-engine: el repo muni-graneros/demo-engine es público pero SIN licencia (todos los derechos son de la Municipalidad)
  y existe una copia buguenocesar92/demo-engine también sin licencia. No lo integres hasta que César aclare de quién es
  el código; mientras, diseña la interfaz del motor de video como adaptador.
- Tokens de LinkedIn/Meta cifrados en .env/BD, nunca en el repo; renovación de tokens y aviso al vencer.
Lo que hace César: crear la cuenta de desarrollador de LinkedIn y su app, la app de Meta + cuenta profesional de
Instagram + Página de Facebook, y el túnel/cuenta de Cloudflare si falta. Deja en el spec la lista exacta de pasos.
Avance en ~/Dev/reports/personal/avance-20261129.md; aviso a dev-ec con el spec listo.
