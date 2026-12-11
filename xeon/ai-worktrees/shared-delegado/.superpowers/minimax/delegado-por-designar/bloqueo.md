# Bloqueo en la Tarea 3 (verificación imposible tal como está escrita)

El comando de verificación de la Tarea 3 sale con exit=1 (registrado en verificacion.txt, `fin tarea=3 exit=1`).

Causa exacta: el último término, `! command grep -q "Sin publicar" CHANGELOG.md`, falla porque `CHANGELOG.md:378`
(texto histórico de la 1.22.x, no tocado por esta tarea) contiene «Sin publicar»:
`Salió en el tag v1.22.0, aunque el CHANGELOG de ese tag la dejaba en «Sin publicar».`
No existe ninguna sección `## [Sin publicar]`, que es lo que el criterio de aceptación quiere evitar.

Los otros tres términos se cumplen: la línea 10 es `## [1.28.0] - 2026-12-06`, la 1.27.4 quedó en la línea 41 intacta
y el párrafo de modulo.md existe.

Arreglar el comando exigiría editar texto histórico del CHANGELOG o cambiar el comando del plan; ninguna de las dos
cosas me corresponde. No relajé nada.

Error mío: encadené la verificación y el commit con `;` y el commit de la Tarea 3 (4826efe) se hizo con la
verificación en rojo. El contenido es el del plan; el commit no se deshizo.

Pendiente: la Verificación final (pest completo, phpstan, pint, escáneres) no se corrió, por parar aquí.
