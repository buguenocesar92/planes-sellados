1. **`www` aún puede terminar en Coolify por el comodín.** El plan quita la redirección, pero deja `islas_sitios_comodin: "*.hefesto-studio.cl"` y no reserva `www`. La validación no detectaría esa ruta indirecta y la prueba de DNS solo comprueba nombres exactos, no el comodín. Añade `www.hefesto-studio.cl` a los reservados y verifica que Caddy lo detenga antes del bloque comodín; prueba también que el comodín no publique ni enrute `www`.

2. **La prueba de regresión de Contabo se contradice con la Tarea 2.** Primero exige que el `vars.yml` actual de main falle; después modifica ese mismo archivo para quitar el apex y `www`. Una vez implementado, esa prueba dejaría de reproducir el estado anterior. Guarda la configuración pre-cambio como fixture inmutable y úsala en la prueba de rechazo; prueba por separado el nuevo `vars.yml`.

3. **Falta actualizar el valor derivado que alimenta Caddy y DNS.** En el `main.yml` adjunto, `islas_puertos_todos` fija `solo_vpn: false` para el puerto web principal. Añadir `solo_vpn` a la isla y cambiar solo `isla.caddy.j2`/`dns.json.j2` no basta: actualiza ese derivado para heredar `i.solo_vpn | default(false) | bool`; de otro modo, el portal podría seguir saliendo público/proxied.

4. **El escaneo estático propuesto no garantiza que no se envíen registros prohibidos.** Los patrones enumerados pueden pasar por alto payloads construidos con `jq`, variables, formatos distintos o llamadas indirectas; la excepción `# apex-corte` también depende de texto fácilmente falsificable. Limita la lista de escritores permitidos y prueba las llamadas con `curl` simulado, inspeccionando endpoint y payload. Mantén una prueba independiente del JSON renderizado para los registros directos y el wildcard.

5. **El booleano no verifica quién aprobó el corte ni la referencia.** Un `-e islas_apex_corte_aprobado=true` satisface la prueba y puede habilitar los registros; el comentario en `group_vars` no demuestra autoría ni aprobación. Describe la variable como una barrera operativa, no como control de identidad, y exige una aprobación verificable mediante el flujo protegido de cambios antes de habilitarla.

6. **Las pruebas de documentación por grep no verifican el estado documentado.** Las frases pueden aparecer en un comentario o junto a afirmaciones contradictorias y aun así pasar. Comprueba el contexto requerido —Pages sirve apex y `www`, portal en subdominio solo VPN, corte pendiente— o revisa el contenido esperado de forma estructurada.

CRITICA: OBJECIONES
