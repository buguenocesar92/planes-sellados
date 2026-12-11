# sitios-puente-inverso
## Objetivo
En la landing de Next-IA (astro-front), entre #comparativa y #cupos, un llamado «¿Necesitas primero el sitio?
Next-IA Sitios lo hace en días.» con enlace «Ir a Next-IA Sitios» a https://sitios.next-ia.cl/.
## Archivos acotados (únicos permitidos en astro-front)
- astro-front/src/components/PuenteSitios.astro (nuevo)
- astro-front/src/pages/index.astro (import + <PuenteSitios /> antes de <CuposFundadores />)
- astro-front/tests/puenteSitios.test.ts (nuevo, sobre dist/index.html)
## Invariantes
- Precondición dura: astro-front limpio en este worktree y en /home/cesar/Dev/personal/next-ia; si no, bloqueo.md y parar.
- Solo tokens hf-* y el patrón del botón secundario de Hero.astro; sin colores, scripts ni estilos en línea.
- El diff final de astro-front contra la base es exactamente esos 3 archivos.
- Sin menciones nuevas de Hefesto; texto literal del encargo.
## No tocar
- Ningún otro archivo de astro-front/, nada de astro-sitios/ ni filament-admin/, la copia dueña de next-ia.
## Estado y siguiente paso
Hoy la copia dueña tiene cambios sin commitear en astro-front: el plan queda bloqueado al construir hasta que
esa sesión commitee (spec §19).
