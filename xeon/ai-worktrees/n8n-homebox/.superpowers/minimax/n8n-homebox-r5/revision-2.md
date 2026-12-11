## Revisión de n8n-homebox-r5 (ronda 2)

Lo construido coincide con el plan sellado y no encontré nada que corregir.

**Archivos literales.** Comparé el diff contra el plan y estos cuatro son idénticos:
- `n8n/kit.json`.
- `n8n/test/workflows.test.mjs`: las 390 líneas, iguales a las líneas 198–587 del plan.
- `n8n/workflows/garantia-por-vencer.json`: nodos, versiones, parámetros, conexiones y `settings` iguales a las líneas 615–1031 del plan.
- `.github/workflows/n8n.yml`.

**README (Tareas 2 y 3).**
- Están las dos tablas, de nodos y de endpoints. Las filas de endpoints son las literales del plan.
- Incluye `EXECUTIONS_DATA_PRUNE=true` y `EXECUTIONS_DATA_MAX_AGE=168`, `n8n >= 1.64` con su evidencia `n8n-nodes-base@1.64.0`, el aviso de la licencia Sustainable Use y la sección «Descartados».
- La línea de `homebox-api` dice que la clave da escritura. También están el riesgo y el permiso mínimo de cada credencial, la rotación, el `errorWorkflow` y cómo apagar «Save failed production executions».
- Las tres frases literales están (n8n-homebox/n8n/README.md:50, :61, :67): la de `GENERIC_TIMEZONE`, la de «más antiguos» y la de «entre el listado y el detalle». Las dos últimas empiezan con mayúscula al inicio de la oración. El grep no distingue esa diferencia de mayúsculas y pasa.
- Documenta el riesgo residual del orden `createdAt`.

**`verificacion.txt` contrastado con el diff.**
- Tarea 1: el rojo esperado aparece (`ENOENT … n8n/workflows`, exit 1).
- Tareas 2, 3 y cierre: 16 pass / 0 fail en cada corrida. Son 16 tests sobre un solo workflow, lo que concuerda con el diff.
- El primer grep de la Tarea 3 salió con exit 1. Se corrigió con el commit `8ab8287` y la nueva corrida dio exit 0. El archivo es de solo anexar y conserva las dos corridas, así que la evidencia es honesta.
- Cierre: no hay atribución a IA en los commits (`log.txt` lo confirma: autor único, mensajes en español), el working tree de `n8n` y `.github` está limpio, y ninguno de los dos escáneres reportó hallazgos de severidad ALTO. `universal-pattern-detector` analizó 0 archivos porque no cubre JSON, MJS ni YAML, así que no aporta señal. El plan solo exige «Hallazgos: 0 ALTO», por eso no es un ítem de cambios.

**Seguridad.**
- No hay secretos ni hosts literales: las URL salen de `Config` con `REEMPLAZAR` y la credencial va solo por nombre, como Header Auth.
- La URL base está fija en `Config` y solo se interpola el id de la API con `encodeURIComponent`. Queda el riesgo de `.`/`..` que el plan ya acepta.
- Las llamadas a la API son solo GET.
- El correo lleva únicamente ids y fechas, sin nombres ni notas de los ítems.
- No se guardan ejecuciones y el workflow llega inactivo.

**Alcance.** Solo se tocaron `n8n/` y `.github/`. Hay un commit extra de README dentro de la Tarea 3, que no queda fuera de alcance. No hubo push.

VEREDICTO: APROBADO
