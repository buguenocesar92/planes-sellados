Las dos objeciones de `critica-copilot-4.md` quedaron resueltas: el plan exige `auth:sanctum` y conecta la misma habilidad en token, configuración y ruta; también verifica pares incompatibles con su acción en la tabla. No encuentro rutas o APIs inexistentes en los archivos revisados. Quedan estas objeciones nuevas:

1. **La autoexención puede convertir una ruta protegida en ruta de verificación.** `estaExento()` acepta cualquier ruta cuyo nombre coincida con `acceso.mfa.nombre_ruta`; basta una configuración equivocada con el nombre del dashboard para omitir MFA allí. Exige una marca explícita en la ruta de verificación —middleware o metadato—, o valida que la acción sea el componente de verificación. Añade una prueba donde el nombre configurado coincide con una ruta protegida y esta sigue redirigiendo al MFA.

2. **La marca de sesión no distingue modelos o guards con el mismo ID.** `estaVerificada()` compara solo `cuenta` y la política. Si una sesión verifica un modelo con ID `7` y luego se autentica con otro modelo/guard también con ID `7`, la marca pasa y puede eludir MFA. Guarda y compara una identidad con namespace —por ejemplo, tipo de modelo/guard más ID— y prueba dos modelos distintos con el mismo ID.

3. **La prueba del CHANGELOG puede pasar aunque la tabla no esté en la sección 0.3.0.** Busca encabezados y filas en todo el archivo, sin comprobar que los pares y acciones estén bajo `## [0.3.0]` → `### Cambios incompatibles`; tampoco verifica la sección `### Seguridad` exigida por el plan. Extrae y valida esas secciones dentro del bloque 0.3.0, incluyendo ACC-01, ACC-02 y ACC-03. No veo evidencia de SSRF, inyección ni secretos expuestos en los cambios propuestos.

CRITICA: OBJECIONES
