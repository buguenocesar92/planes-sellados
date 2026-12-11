# Crítica Codex (codex exec -s read-only), 4-dic, r2 — veredicto literal

1. `plan.md:325` y `tests/Generador/ObsidianSyncTest.php:242`: las expectativas de carpeta/MOC se calculan desde `Dominio`, la misma fuente de implementación. Un cambio coordinado en `Dominio` y el escritor podría pasar. Corrección: añadir una aserción independiente del contrato, por ejemplo comparando un hash conocido de carpeta y MOC.

2. `plan.md:211`: el guardián analiza solo contenido línea por línea y omite symlinks, archivos ausentes y nombres de rutas. No detecta concatenaciones entre líneas ni una ruta versionada con la palabra prohibida. Corrección: validar también rutas, rechazar archivos versionados ilegibles/ausentes y añadir casos multilínea.

3. `plan.md:329` y `plan.md:346`: el control de alcance solo limita archivos, no cambios dentro de ellos. El árbol real ya contiene cambios ajenos al reemplazo, como `tests/Generador/ObsidianSyncTest.php:36` y `:136`. Corrección: validar el diff contra un parche esperado o una lista explícita de hunks permitidos.

4. `plan.md:291`: `grep -q "rojo=1 exit=1"` acepta evidencia vieja o manipulada; no verifica que corresponda al comando rojo ni que exista su bloque completo. Corrección: comprobar comando, marca `inicio`, marca `fin` y, preferiblemente, el espejo generado por `verificar.sh`.

5. `plan.md:353` y `plan.md:362`: la dependencia de Tarea 1 solo comprueba que el guardián exista, esté limpio y tenga un commit. Un guardián debilitado en otro commit podría pasar. Corrección: comparar el blob de `HEAD` exactamente con `b80a4c88:tests/Generador/SinNombresDeOtraEntidadTest.php`.

6. `plan.md:378` y `.gitleaks.toml:9`: el escaneo final apunta a `tests/Generador`, pero esa ruta está allowlisteada; además no revisa historial. No cubre efectivamente credenciales accidentales en esos tests. Corrección: ejecutar el mismo alcance que CI (`gitleaks dir .` y `gitleaks git . --log-opts=HEAD`) y usar una configuración que sí inspeccione los archivos modificados.

7. `plan.md:295` y `:360`: usa `vendor/bin/pint --test`, contrario a las reglas del proyecto, que exigen ejecutar Pint para corregir formato. Corrección: usar `vendor/bin/pint --dirty --format agent` y verificar después el diff permitido.

No ejecuté tests ni red.

CRITICA: OBJECIONES
