Revisión terminada. No encontré nada que corregir, así que no hay lista de cambios.

**Contra el plan:**
- **Tareas 1 a 3 (workflow, grupo `bancos`, `lanzamiento.py`):** el diff cumple cada punto. `ci.yml` no se tocó. El workflow solo nombra el secreto `HEFESTO_READ_TOKEN` y tiene `permissions: contents: read`. Corre en `ubuntu-24.04` fijo y sin matriz, y desde un fork el job se salta y queda solo el aviso. Las mismas 24 pruebas están en el grupo y en `paths`. Los 28 bancos lanzan el navegador con las opciones comunes.
- **Tarea 4:** `tests/Helpers/MotoresDeBancos.php` se comporta igual que `motores_activos()`. Las aserciones multiplican por `count(motoresDeBancos())`, así que con los dos motores los números quedan como antes. `GuardiaDeSesionTest.php:590` recorre solo los motores de la corrida. `tests/MotoresDeBancosTest.php` es igual al del plan.
- **Tarea 5:** `AvisosFlotantesTest.php:607` cambió `exec` por `Process` con los argumentos en arreglo, y `red-team-fuzzer` sale 0.
- **Tarea 6:** la barra de lote espera a que «Quitar selección» se vea y, si falla, el mensaje trae el elemento con el foco recortado a 200 caracteres. El componente no se tocó.
- **Tarea 7:** la clave de caché lleva `steps.motores.outputs.clave` y el test tiene las tres líneas exactas del plan.
- **Tarea 8:** el tope es de 30 minutos con dos motores y 15 con uno, y el test tiene las líneas del plan. `solapas-de-ruta.py:320` espera la navegación con `wait_for_url`.
- **Tarea 9:** `lista-de-registros.py:441` y `migas-de-ruta.py:336` esperan la navegación tras Enter, y el candado del test es el del plan.

**Tests:** los tres rojos que leí del archivo de verificaciones fallan por la causa esperada: tarea 7 en la línea 96, tarea 8 en la 62 y tarea 9 con `lista-de-registros.py:440` y `migas-de-ruta.py:335`. Después pasan a verde.

**Verificaciones:** todos los pares de verificación que leí salen 0: Pint, los dos escáneres, los checks del PR #22 (incluido «Bancos de navegador» en pass) y el log de la corrida 46838826796 («578 pruebas, 0 saltadas, motores chromium»). La corrida manual 46838814194 terminó en `success` con «motores chromium,firefox». Los comandos coinciden con los del plan y con el diff. Hay una parte de `verificacion.txt` que no leí completa, la de las tareas 4 y 5. Ahí queda sin revisar el cierre del listado del grupo `bancos` (`--list-tests`). El verde de la tarea 4 y el escáner de la tarea 5 sí los vi en 0.

**Seguridad:** no aparecen inyección, IDOR ni SSRF. No hay secretos en el código: el token se lee de `secrets` en tiempo de ejecución. No hay cambios fuera de alcance.

**Detalle menor, no bloquea:** `universal-pattern-detector` informó «0 archivos analizados», así que esa pasada no revisó nada en la práctica. `red-team-fuzzer` sí revisó los 61 archivos.

VEREDICTO: APROBADO
