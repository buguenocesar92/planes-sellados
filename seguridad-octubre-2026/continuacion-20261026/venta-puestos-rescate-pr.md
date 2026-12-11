El build original capturado en `rescate/` contiene la configuración del proyecto Firebase anterior e impedía escanear el árbol sin enviar esa clave al proveedor. Esta rama conserva sus 43 archivos en el tag `evidencia/rescate-2026-10-15`, retira la carpeta del árbol y redacta el valor que también aparecía en el documento de ingeniería inversa.

Las herramientas `pretty` y `fidelidad` recuperan la evidencia desde el tag. El build publicado de la aplicación sigue saliendo de `app/dist`; no hay cambios en `app/src` ni reescritura del historial.

Validación: build correcto, tag con 43 archivos, cero archivos versionados bajo `rescate/` y export de HEAD sin hallazgos de gitleaks. La redacción recibió `VEREDICTO: APROBADO` definitivo de `claude-api`; la extracción y herramientas fueron revisadas previamente. Los ocho fallos unitarios observados también se reprodujeron en la base y se dejan identificados como deuda previa.

Este PR se abre hacia `main` para revisión. Su fusión queda fuera de esta publicación.
