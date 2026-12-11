He revisado el plan contra el código: `cd.yml:430-606`, `CdEsperaAlCiYVuelveAtrasTest.php:247-487`, `limpieza-ghcr.yml`, `LimpiezaGhcrTest.php`, `ImagenEnMinusculasTest.php:101-102`, `tests/Feature/WorkflowDeDespliegueTest.php`, `docs/DESPLIEGUE.md` y `.gitignore`. El plan está bien armado: tiene tres objeciones menores de redacción y dos huecos de alcance que deberían anotarse.

**Lo que comprobé que sí funciona:**
- **Tarea 1, test 3:** el rojo sobre la base es real.
  - `SHA_ANTERIOR` sale de la marca `IMAGEN:SHA_VIEJO` (`cd.yml:436`), así que coincide con `IMAGEN_ANTERIOR`.
  - `SHA_VIEJO` son 40 `b` (`:249`), por lo que `FALLA_SI` (`a{40}`) no toca la línea de la vuelta atrás.
  - Sin `--pull`, el doble crea `.sin-subir` y `curl` sale 7, así que el script avisa «TAMPOCO responde» (`cd.yml:586`).
  - Con el cambio, la regex de `:91` coincide.
- **Tarea 1, test 5:** cuenta bien. Sobre la base hay exactamente un `up -d` de la imagen nueva (`cd.yml:606`); el `pull` (`:506`) y el `run` (`:520`, `:595`) no coinciden.
- **Ajuste de `:371`:** es necesario. `:400` no se rompe, porque ahí se sale en `cd.yml:536`, antes de armar la trampa en `:590`.
- **Paso 0:** `.superpowers/` está en `.gitignore:51` y el HEAD de la rama es `f83e1e4`, así que la condición del paso 0 se cumple.
- **Comentario nuevo en `cd.yml`:** no contiene `ghcr.io/…` escrito a mano, que es lo que prohíben `ImagenEnMinusculasTest.php:101-102` y `WorkflowDeDespliegueTest.php:127-132`.
- **Tarea 2, rojos 1, 3, 4 y 5:**
  - La base no consulta el tipo de dueño y sale 0; el caso 2 pasa sobre la base, como dice el plan.
  - Con el cambio, `$*` del doble es `api users/graneros-municipalidad --jq .type`.
  - La línea `--jq` del listado no contiene `/users/`.
  - Como el listado falla en el doble, nunca se llega a `GITHUB_ACTOR`, que bajo `set -u` habría roto el script.

**Objeciones:**

1. **Tarea 2, caso 5: la variable `$script` no existe.** El plan dice «sobre `$scriptLimpieza()`, `expect(str_contains($script, …))`», pero nunca la define. Un implementador literal tendría `Undefined variable $script` y un `TypeError` de `str_contains(null)` (el archivo usa `strict_types`).
   *Corrección:* `it('ningún llamado a la API de paquetes escribe la ruta de usuario a mano', function () use ($scriptLimpieza): void { $script = $scriptLimpieza(); … })`, con `expect(substr_count($script, '/$PREFIJO/$OWNER/packages'))->toBe(2)`.

2. **Tarea 2, casos 3 y 4: las aserciones «NO contiene» no tienen forma literal.** `tests/Feature/WorkflowDeDespliegueTest.php:8-12` documenta la trampa: en Pest, `->not->toContain('x', 'mensaje')` pasa siempre, porque recibe varios patrones y no un mensaje.
   *Corrección:* fijar la forma exacta, por ejemplo `expect(str_contains($r['salida'], 'Tipo de dueño inesperado'))->toBeFalse()` y `expect(str_contains($r['bitacora'], 'packages/container'))->toBeFalse()`. Prohibir `->not->toContain` con más de un argumento.

3. **Tarea 2: el ayudante no especifica cómo importar `Process` ni el docblock.**
   *Corrección:* agregar `use Symfony\Component\Process\Process;` arriba de `LimpiezaGhcrTest.php`, junto al `use … Yaml`. Dar al ayudante el docblock `@return array{codigo: int, bitacora: string, salida: string}`, igual que `CdEsperaAlCiYVuelveAtrasTest.php:269`. Así sigue la convención del repo aunque PHPStan solo analice `app` (`phpstan.neon:6-7`).

4. **Falta un criterio de aceptación después del merge para el borrado en la organización.** Ningún test ejecuta el `DELETE` (el plan lo reconoce). Tampoco se comprueba que `GITHUB_TOKEN` pueda listar y borrar versiones de `/orgs/graneros-municipalidad/packages/container/rrhh-graneros`: hace falta que el repo tenga rol Admin en «Manage Actions access» del paquete de la organización.
   *Corrección:* en «Fuera de alcance» o en una nota del cierre, agregar: «Tras el merge, el arquitecto lanza `workflow_dispatch` con `simular=true` y comprueba en el log que aparezca `rrhh-graneros: N versiones, … conservadas` y no `::warning::No se pudo listar`».

5. **Falta en «Fuera de alcance» el paquete viejo `ghcr.io/muni-graneros/rrhh-graneros`.** Queda en la cuenta de usuario y sigue gastando cuota: la limpieza nueva ya no lo toca, porque el dueño ahora es la organización.
   *Corrección:* agregar a «Fuera de alcance»: «El paquete anterior a la transferencia en la cuenta muni-graneros se limpia a mano o en otro carril».

No encontré rutas ni APIs inventadas, inyección, IDOR, SSRF ni secretos expuestos. Lo que el plan dice haber comprobado y yo no pude verificar, porque esta sesión no tenía Bash: que este Pest acepte `--exclude-filter` y que Compose v5.8.0 respete `--pull missing` por encima del `pull_policy` del compose.

CRITICA: OBJECIONES
