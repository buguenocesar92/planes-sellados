Revisé la rama completa contra el plan, desde la base `8b0321ca`. Lo que comprobé:

- **Tarea 1 (commit `9b0d1bdd`, solo tests).** Los nueve pasos están en el diff tal como los pide el plan:
  - En `tests/Feature/PerfilDeInstitucionTest.php`: el segundo factor marcado como verificado (línea 32), la segunda cuenta `super_admin` (línea 58), las aserciones de la zona horaria y el caso nuevo «vaciar la zona horaria…».
  - En `tests/Feature/Sitio/PieDelSitioTest.php`: los dos casos de base caída restauran `database.default` en un `finally`, y el caso del pie exige `<footer`, el aviso de develop literal y «Hecho con Hefesto».
  - En `tests/Generador/SinNombresDeOtraEntidadTest.php`: la excepción `cierres-aceleracion-design.md:25` está borrada.
  - En `tests/Feature/PerfilInstitucionTest.php`: el caso del modelo con `zona_horaria = null`.

  El commit toca solo esos cuatro archivos.
- **Tarea 2 (commit `8ff3e9ec`, código).**
  - En `pie.blade.php`, el comentario ya no escribe la directiva y el aviso vuelve a ser el de develop: la línea del aviso no aparece en el diff contra la base, así que quedó igual que antes.
  - En `PerfilDeInstitucion.php:162-175`, `fill()` recibe `null` cuando no hay perfil, y el campo de zona horaria lleva `->required()`.
  - En `PerfilInstitucion.php`, el evento `saving` pone `America/Santiago` antes de `validar()`.

  El conteo de líneas (4/1, 6/0, 6/3) y los archivos coinciden con el plan.
- **Tarea 3 (las pruebas en GitHub).**
  - El rojo del commit A está documentado en `rojo-github.md`: los siete fallos esperados y ningún otro. El del administrator falla por el NOT NULL de `zona_horaria`, no por un 302 ni un 403, así que el arreglo del segundo factor funcionó. Los tres casos corregidos solo con tests y «cada excepción apunta…» no están entre los fallidos.
  - El verde de B está registrado con `ci-github.sh` sobre `8ff3e9e`: 13 checks, todos verdes, incluido «Pint + Pest». Esto resuelve el único ítem de la revisión 1.
- **Tarea final.** `php -l`, gitleaks, `red-team-fuzzer` y `universal-pattern-detector` terminan con `exit=0` y sin hallazgos altos. El aviso medio de `seo.blade.php:51` (el JSON-LD con `json_encode` y las banderas `JSON_HEX_*`) no es explotable. Los hallazgos bajos piden patrones de diseño que el plan ya descartó.
- **Seguridad.**
  - El tenant sale de la configuración, no se asigna en masa y no se puede cambiar.
  - `guardar()` vuelve a comprobar el permiso dentro de la acción.
  - El aviso de privacidad solo acepta URL https.
  - No hay secretos en el código.
- **Alcance.** No hay cambios fuera de alcance ni permisos ampliados. Siguen abiertas dos cosas que el plan dejó explícitamente fuera:
  - Tu decisión sobre si el perfil de la institución lo edita `administrator` o solo `super_admin`.
  - La PR #267 no se fusiona: toca zona sensible (migración, workflows, `.env.example`).

No encontré problemas.

VEREDICTO: APROBADO
