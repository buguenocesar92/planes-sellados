MiniMax y arquitecto: automode — 2026-10-27

Cambios preparados:
- Configuración compartida de Claude/MiniMax: bypassPermissions por defecto, sin reglas ask ni sandbox adicional.
- Se eliminan las denegaciones generales de curl, wget, creación de repos/releases, migrate --force y tinker.
- claude-switch minimax arranca sin confirmaciones; respeta modos elegidos explícitamente y --restricted del revisor.
- minimax-construye usa bypassPermissions; deja de cargar las instrucciones contradictorias del antiguo implementador-tdd.
- Revisores Claude, Claude API y MiniMax: solo lectura y dontAsk.
- Skill, reglas globales y hook de sesión: completar la tarea autorizada sin repetir permisos; confirmaciones del arquitecto automáticas cuando haya cuota.
- guard-bash permite cd con lecturas relativas y publicaciones incluidas en la tarea; conserva protecciones de secretos y operaciones destructivas.
- Plan sellado, revisiones y separación de entidades conservados.

Validación realizada antes de instalar:
- Bats: 134/134 pruebas aprobadas (lanzador y suite completa del arquitecto).
- Integración con CLI simulada: constructor -> claude-switch -> claude en bypassPermissions; revisor en dontAsk.
- 18 decisiones de hooks verificadas sin ejecutar los comandos examinados.
- Skill Creator: Skill is valid.
- ShellCheck: ningún aviso nuevo; tres avisos preexistentes en proveedores.sh permanecen iguales.
- Sin llamadas a APIs reales ni consumo de cuota durante la validación.

Las pruebas de hooks preparan el JSON antes de arrancar el consumidor para evitar SIGPIPE cuando un hook termina anticipadamente.

cambios.patch contiene el cambio completo a la configuración instalada.
instalar.py verifica hashes, respalda los originales, instala de forma atómica por archivo y revierte si hay un error.
instalar.py --restaurar permite volver al respaldo, comprobando que no existan cambios posteriores.
Los cambios aplican al iniciar una sesión nueva. Las sesiones abiertas pueden conservar modo e instrucciones previos.

Instalación aplicada y verificada: 13 archivos coinciden con los hashes del paquete probado. Lanzador instalado y fuente sincronizados. Respaldo disponible en respaldo/.
