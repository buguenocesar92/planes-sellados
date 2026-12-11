Revisé el plan, el diff, `log.txt` y `verificacion.txt`. El diff toca solo los cinco archivos del plan y no tiene cambios fuera de alcance. Cada tarea cumple sus criterios de aceptación.

**Tarea 1: vuelta atrás con `--pull missing`**
- `.github/workflows/cd.yml:581-584`: el comentario y la línea coinciden literalmente con el plan. El `up` de la imagen nueva sigue sin `--pull`.
- En `tests/Unit/CdEsperaAlCiYVuelveAtrasTest.php`:
  - El doble de `docker` va antes de `FALLA_SI`, como pide el plan.
  - El doble de `curl` coincide exactamente con el plan.
  - `IMAGEN_ANTERIOR` está en el entorno y el docblock está actualizado.
- El test nuevo `test_la_vuelta_atras_usa_la_imagen_local_aunque_el_registro_no_la_entregue` prueba el comportamiento real. Sin el arreglo, la vuelta atrás cae en el doble, el sitio queda sin responder y el test falla. El rojo registrado falla en `:408` con la salida esperada.
- El candado `test_la_imagen_nueva_se_baja_siempre_del_registro` es literal al plan y pasa sobre la base.
- El ajuste de `:379` hace la aserción más estricta, como autoriza el plan; no se relajó ninguna aserción.

**Tarea 2: limpieza de GHCR con `/orgs` o `/users`**
- `.github/workflows/limpieza-ghcr.yml:63-80`: el bloque coincide con el plan.
- Las dos rutas `/$PREFIJO/$OWNER/packages/...` tienen la forma literal exacta.
- Si no puede consultar el tipo del dueño, o el tipo es otro, el script falla con `exit 1` antes de listar o borrar.
- En `tests/Unit/LimpiezaGhcrTest.php`:
  - El ayudante usa prefijo, nowdoc y `finally`.
  - Los cinco casos tienen las descripciones literales del plan.
  - Las negaciones usan siempre `str_contains(...)->toBeFalse()`, como exige el plan.
- El rojo coincide con lo esperado: fallan los casos 1, 3, 4 y 5, y el 2 pasa.

**Tarea 3: documentación**
- Cambiaron solo `docs/DESPLIEGUE.md:42` y `:206`, y la verificación salió 0.

**Verificación final**
- Pest: 55 tests pasan.
- Pint pasa.
- actionlint pasa sobre los dos workflows.
- El grep sobre `cd.yml` sale 0.
- Los dos escáneres no reportan hallazgos.
- Los commits están en español y sin atribución a IA.

**Seguridad:** no hay secretos en el código ni inyección. `$OWNER` viene del contexto de GitHub y va entre comillas. No aplican SSRF ni IDOR.

Dos observaciones que no bloquean:
- El primer candado 0b de la tarea 1 terminó con salida 1: MiniMax aplicó el ajuste de `:379` antes de lo que mandaba el plan. Ese bloque igual muestra que el arnés modificado no rompió nada: los tres casos fallaron solo en la aserción nueva, que la base no podía cumplir. El 0b se repitió después, aunque el plan lo pedía una sola vez, y el registro no muestra si esa repetición corrió sobre la base. No es corregible a estas alturas ni cambia el resultado.
- `universal-pattern-detector` reporta «0 archivos analizados», así que esa pasada no aporta evidencia sobre este diff.

VEREDICTO: APROBADO
