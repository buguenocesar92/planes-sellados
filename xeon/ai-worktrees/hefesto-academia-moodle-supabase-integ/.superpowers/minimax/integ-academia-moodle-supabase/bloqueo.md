# Bloqueo: verificacion.txt con bloque abierto desde la Tarea 2

Mi primer intento de la verificación 2 (`verificar.sh ... 2 'out=$(carga-segura ... ensayo-restauracion.sh)...'`) se corrió en
primer plano y el timeout de la herramienta lo mató durante el build de la imagen de Moodle. Eso dejó en `verificacion.txt`
(línea 8) un `### VERIFICAR inicio tarea=2` sin `fin`, y `verificar.sh` ahora rechaza todo anexo (salida 65: «rehaz con un slug r2»).
No edito verificacion.txt. Efecto: las tareas 2, 3, 4, final y los escáneres no pueden registrarse en este slug.
Ejecuto igualmente cada comando de verificación a mano, sin registrar, y lo informo en reporte.md. Requiere que el arquitecto
abra un slug r2 (o limpie el bloque) para registrar la evidencia.
