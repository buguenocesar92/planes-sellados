Revisé el plan contra el código real: `desplegar.yml:442-674`, `limpieza-ghcr.yml` completo, los dos Feature de despliegue, `LimpiezaGhcrTest.php`, `HealthcheckDeArranqueTest.php` y `feature-sin-app.sh`. Casi todo cuadra:

- Las líneas que cita el plan son las correctas (`:466` `docker tag`, `:472` `git reset --hard "$SHA"`, `:605-632` el override, `:646` el `up -d`, `:674` la trampa).
- Los rojos fallan por el comportamiento y no por errores de PHP.
- Las expresiones regulares de la trampa y del `git reset` no confunden el comentario de `:430` ni el `git reset` de `:601`.
- El `fallaLaVuelta` modificado sigue funcionando y el doble de `gh` de la Tarea 2 cubre bien los casos.

Quedan estas objeciones:

1. **Trampa de `grep` en el doble de `docker` (Tarea 1, `DespliegueSinDependenciaDelRegistroTest.php`, bloque que reemplaza `:167-175`).** El plan dice «con `--pull missing`» y «con `--pull never`», pero no dice cómo detectarlo. Si el implementador escribe, siguiendo lo que ya hay en el archivo, `echo "\$linea" | grep -q '--pull missing'`, `grep` toma el patrón como una opción desconocida y sale con código 2, que se lee como «no coincide». Entonces la línea cae en la rama «sin ninguna», se anota `pull-del-registro` y, con `registroSinImagen=true` por defecto, el doble sale con 1. El caso existente de `:228` queda rojo con el arreglo bien hecho y el constructor se pierde depurando el doble.
   **Corrección:** fijar la detección en el plan. Por ejemplo: `case "\$linea" in *"--pull never"*) …;; *"--pull missing"*) …;; *) …;; esac`, o bien `grep -qF -- '--pull missing'`. Agregar: «nunca `grep` con un patrón que empiece por `-` sin `--`».

2. **Documentación posiblemente desactualizada (Tarea 1 y Fuera de alcance).** El plan deja fuera `docs/` sin comprobar si algún documento describe el override `pull_policy: never` o `rollback-pull-policy`. Comprobé los `README*.md` de la raíz y el comentario de `desplegar.yml:442-454` (sigue siendo correcto), pero no los 26 `.md` de `docs/`. Si alguno describe el mecanismo viejo, queda mintiendo después del cambio.
   **Corrección:** antes de sellar, buscar `pull_policy: never|rollback-pull-policy|ARCHIVO_PULL_ROLLBACK` en `docs/`. Si hay coincidencias, agregar esos archivos a la Tarea 1 con el texto nuevo. Si no hay ninguna, anotar en «Fuera de alcance» que se buscó y salió vacío.

3. **La rama `--pull never` del doble no la ejerce ningún caso (Tarea 1).** Ningún test ni el workflow generan `--pull never`, así que esa rama queda como código del test que nadie prueba y que un constructor podría escribir mal sin que nada lo note.
   **Corrección:** quitar `--pull never` de la semántica del doble y dejar solo `nunca=1` (para seguir modelando la versión anterior), `--pull missing` y «sin ninguna». La otra opción es agregar un caso que la use; no veo motivo para eso.

No encontré riesgos de inyección, SSRF ni secretos. El `OWNER` sale de `GITHUB_REPOSITORY_OWNER`, el tipo se valida con un `case` cerrado y ante un error se aborta antes de borrar nada.

CRITICA: OBJECIONES
