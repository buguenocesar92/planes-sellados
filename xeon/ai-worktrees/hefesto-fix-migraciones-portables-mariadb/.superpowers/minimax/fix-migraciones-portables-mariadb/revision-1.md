Sin problemas que exijan cambios. Contrasté el diff con el plan sellado y con `verificacion.txt` (no ejecuté nada; es revisión de solo lectura).

**Cumplimiento por tarea**

- **Tarea 1** (`tests/Feature/MigracionesPortablesTest.php:70-87` y `:118-149`): `tablasDe()` y el test nuevo son literales al plan. El test original conserva todas sus aserciones y `tablasDe()` lanza `RuntimeException` si la conexión no declara esquema. No se tocó ninguna migración.
- **Tarea 2**:
  - `.github/workflows/ci.yml:30-35`, `:79-81` y `:153-165`: comentario, tres variables pegadas a las `PGSQL` y bloque con marcadores sin línea en blanco antes de `- name: Migraciones`, como pide el plan.
  - `tools/aplicar-motor-db.php:272-277`: ancla de seis líneas y `reemplazarBloque` según el plan.
  - `tests/Generador/MotorPostgresTest.php`: los dos candados son literales.
  - El docblock de cabecera quedó actualizado.
- **Tarea 3**: `CHANGELOG.md` literal, bajo `## Sin publicar`.
- **Alcance**: el diff toca solo los cinco archivos listados. Tres commits, uno por tarea, en español y sin atribución a IA.

**Verificaciones (coinciden con lo esperado)**

| Verificación | Resultado registrado |
|---|---|
| T1 rojo | `2 failed, 3 warnings (12 assertions)`, con los dos mensajes previstos |
| T1 verde | `rc=0 aserciones=12`; Pint `PASS 1 file` |
| T2 rojo | falla el candado del árbol base; segunda corrida roja con `Duplicate key "PORTABILIDAD_MARIADB_HOST"` antes de ajustar la herramienta |
| T2 verde | 611 aserciones, `Política de workflows OK`, exit 0 |
| Simulación del paso del CI | imprime `1`, exit 0 |
| Pint / PHPStan T2 | `PASS 3 files` / `[OK] No errors` |
| Escáneres (final) | red-team 0 ALTO; pattern-detector 0 ALTO, 2 BAJO en llamadas `reemplazarAnclado` |
| Cierre (final) | T1 `rc=0 aserciones=12`; candados T2 exit 0; suite Feature `830 warnings, 1 risky (3331 assertions)`, exit 0 |

El T2 rojo mostró un fallo por corrida y no los dos a la vez que anticipaba el plan. Es coherente con el diff: en la base, la herramienta ya dejaba `PORTABILIDAD_MARIADB_HOST` una sola vez, así que el candado de postgres solo se pone rojo cuando `ci.yml` ya declara los dos motores.

**Seguridad**

Sin inyección, IDOR ni SSRF: el paso nuevo usa SQL literal contra `127.0.0.1`. `MARIADB_ROOT_PASSWORD` es la credencial desechable del servicio efímero que ya estaba en `ci.yml:43`; no entra ningún secreto nuevo.

**Observaciones no bloqueantes (son del plan, no del constructor)**

1. `.github/workflows/ci.yml:30-35`: en un proyecto `--db=postgres` este comentario sobrevive y sigue nombrando el paso «Crear la base de portabilidad en MariaDB», que la herramienta quita. El candado solo vigila `BASE-DE-PORTABILIDAD` y los nombres de paso, así que no lo detecta. Es un comentario desfasado sin efecto funcional; conviene un carril aparte.
2. La bajada del contenedor `fix-maria-portables` (Tarea 3, paso 4) no queda en `verificacion.txt`. El plan no exigía registrarla (`grep -c` con `0` sale con 1) y no puedo comprobarla desde aquí: conviene confirmarlo con `docker ps -a`.
3. El pattern-detector analizó 1 archivo (excluye `tests/` y YAML), así que su «0 ALTO» solo cubre `tools/aplicar-motor-db.php`.

VEREDICTO: APROBADO
