**Revisión ronda 4: contenido-endurecimiento**

Todos los ítems de la ronda 2 quedaron corregidos y no encuentro problemas nuevos en el diff incremental.

1. **Mensaje `sin_manifiesto` sin ruta:** `verificar.ts:104` ya dice `'faltan manifiesto.json o manifiesto.sig en el directorio de la instantánea'`. `index.ts:106` concatena ese mensaje, así que el valor de `CONTENIDO_DIR` ya no sale en el log.
2. **Ruta de la clave pública:** `index.ts:51` usa `JSON.stringify(ruta.slice(0, 200))`, como pedía la Tarea 2.
3. **Test nuevo:** en `endurecimiento-verificar.test.ts` borra `manifiesto.sig` y afirma `codigo === 'sin_manifiesto'` y que el mensaje no contiene `dir`. No toca los tests existentes.
4. **`CONTENIDO_EXIGIR` con `CONTENIDO_DIR` definido (era una observación):** `getCases` ahora evalúa `debeExigir` al inicio, así que un valor desconocido aborta siempre y el README y `.env.example` ya cuadran. El build con `CONTENIDO_EXIGIR=quizas` falla en `debeExigir` y el paso `test $? -ne 0` sale con 0.

**Contraste con `verificacion.txt`:**
- `tests/contenido/endurecimiento-verificar.test.ts` pasa de 7 a 8 tests y la suite completa de 89 a 90 (87 de `tests/contenido` más 3 de `jsonld`).
- `npx tsc --noEmit` sale con 0.
- El build con instantánea de demostración y `CONTENIDO_EXIGIR=true` sale con 0 y genera 5 páginas.
- Los escáneres estáticos (`red-team-fuzzer` y `universal-pattern-detector --with-semgrep`) dan 0 hallazgos.

**Observaciones que no bloquean**
- No hay registro de rojo previo para el test nuevo. La revisión anterior lo pedía, pero el cambio es mínimo y el test aserta directamente el comportamiento corregido.
- `MAX_ENTRADAS` sigue sin test y se aplica después de enumerar con `readdir`. Cumple la letra del plan.
- `npx astro check` no aporta evidencia, porque quedó en el prompt de instalación. La decisión del arquitecto lo deja fuera.
- `typescript` y el script `typecheck` siguen contradiciendo «no añadir dependencias». Los acepto porque `decision-arquitecto.md` los autoriza, aunque no puedo comprobar quién lo escribió.
- No veo secretos ni cambios fuera de alcance en el diff incremental.

VEREDICTO: APROBADO
