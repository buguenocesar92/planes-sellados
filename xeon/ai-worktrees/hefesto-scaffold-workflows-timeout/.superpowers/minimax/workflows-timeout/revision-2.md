**Revisión ronda 2: `workflows-timeout`**

La revisión anterior aprobó sin observaciones, así que no queda ningún ítem pendiente.

Contrasté contra el plan el diff completo desde `a62d497a`, los commits y `verificacion.txt`:

- **T1.** El test calza al pie de la letra con el plan y el archivo tiene modo 755. La regex de instalador remoto pasa de `[^\n|]` a `[^|]`, en `check-workflow-policy.sh:95` del diff. El rojo registrado coincide con el esperado: «se esperaba salida 1 y fue 0».
- **T2.** Cada preset cambia una sola línea: `astro-cloudflare-pages.yml` pasa a la expresión de pull_request y `terreno-cloudflare-pages.yml` a `false`. El `group` no se toca y `ACEPTACION_T2_OK` está registrado.
- **T3 y T5.** Los bloques de test son idénticos a los del plan, y ningún caso anterior cambió. Revisé la lógica a mano:
  - El awk de jobs devuelve `SIN`, `FLUJO` o `ILEGIBLE`, reconoce `jobs: # comentario` e ids entre comillas, y falla cerrado con sangría de 4, con `jobs:` en flujo y sin jobs.
  - `valor_cancelar` toma completa la expresión `${{…}}`, con o sin comillas, y si no, corta en ` #`, `,` y `}`.
  - `"true"` falla cerrado en CI.
  - Un despliegue revisa todo `cancel-in-progress` en cualquier nivel.
  - `on_re` cubre `'on'`, `"on"` y `true:`.
  - La clasificación por `name:` incluye publicar y produccion/producción.
  - Los casos verdes y rojos que enumera el plan cuadran con este código.
- **T4.** El paso nuevo del job `policy` en `supply-chain.yml` deja el numstat en `3 0`. La documentación incluye «forma de flujo», la sangría estándar, la regla de despliegue y el comando del test.
- **Verificación.** Hay registro verde de T1 a T5 y de la verificación final: los tests, `shellcheck`, `aceptacion-t2.sh`, la compuerta de rutas contra `a62d497a`, `red-team-fuzzer` y `universal-pattern-detector`. Los tres verdes intermedios de T5 que salieron con 1 quedan superados por la corrida en serie posterior, que salió 0.
- **Alcance.** El diff toca solo las rutas permitidas.
- **Seguridad.** No hay secretos en el código, ni inyección: la entrada son archivos del propio repo.
- **Commits.** Los mensajes están en español y ninguno trae atribución a IA.

Dejo tres observaciones que no bloquean el veredicto, porque ningún criterio de aceptación las cubre:

1. `tools/security/check-workflow-policy.sh:201` (líneas del diff): en un despliegue, una clave entre comillas como `"cancel-in-progress": true`, o con un espacio antes de los dos puntos, no casa con `cancel-in-progress:`, así que la regla 3 deja pasar el caso en vez de fallar cerrado. Si se quiere cerrar, se puede ampliar el grep a `["']?cancel-in-progress["']?[[:space:]]*:` y agregar un caso al test. Queda para una tarea aparte.
2. `tools/security/check-workflow-policy.sh:150`: un valor como `${{ github.event_name == 'pull_request' }}${{ true }}` pasa como expresión de pull_request, porque el regex solo ancla el comienzo. Es un caso artificial; si se quiere cerrarlo, basta exigir el fin de cadena después de la expresión y de las comillas opcionales.
3. `universal-pattern-detector` informó «0 archivos analizados» porque no lee `.sh`. Esa salida no demuestra nada sobre los scripts. La cobertura real la dan `shellcheck` y la batería del test.

VEREDICTO: APROBADO
