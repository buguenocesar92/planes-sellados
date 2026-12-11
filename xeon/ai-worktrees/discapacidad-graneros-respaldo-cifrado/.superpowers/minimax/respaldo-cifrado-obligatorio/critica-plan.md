Contrasté el plan con `ci-cd.yml:649-1065`, `DespliegueConRespaldoTest.php`, `README.md:130-291` y con `plataforma-graneros/deploy/respaldos/{lib-respaldo.sh,restaurar-graneros.sh}`. Casi todo cuadra:

- Las líneas citadas existen: `:660`, `:668`, `:751-767`, `:776`, `:805-871`, `:1032` y `:1063`.
- La clave pública coincide con `lib-respaldo.sh:7`.
- `restaurar-graneros.sh` acepta `<isla> --archivo` (`:63-72`) y carga con `mariadb -uroot` sin nombrar la base (`:231`), así que `--databases` es necesario.
- Seguí el arnés a mano en sus seis casos de fallo, el caso sano y la retención, y las aserciones discriminan bien. Si faltara `pipefail`, el caso «falla» diría «truncado» y no «Falló el respaldo cifrado», así que el test lo detecta.

Quedan estas objeciones:

1. **El rojo puede salir rojo por un motivo equivocado, y la r3 no se ejecutó** (`plan.md:538-545`). El propio plan dice «La r3 no se volvió a correr». `verificar.sh --rojo` solo exige que la salida sea distinta de 0, y eso también lo da un archivo con un error de sintaxis o una constante redefinida. Que todos fallen así es indistinguible de que fallen bien.
   **Corrección:** antes de sellar, el arquitecto corre el rojo de la r3 sobre `2be9fde` y pega el resumen real. En la Tarea 1 se agrega: «El rojo vale solo si Pest informa 18 tests: 17 fallidos y 1 aprobado (o 16 fallidos, 1 aprobado y 1 saltado si el equipo trae `/usr/bin/age`). Los fallos deben ser aserciones o el `RuntimeException` de "faltan las marcas", nunca `ParseError`, `Error` ni "Cannot redeclare". Si no es así, detenerse y reportar».

2. **No se verificó que este runner encuentre `age`** (`plan.md:40-42`). El plan dice que se comprobó en el runner de seguridad-graneros y que «es el mismo host». Pero el propio bloque reconoce que «cada isla tiene su runner y su PATH», y el workflow dice que en el VPS hay un usuario por isla (`ci-cd.yml:666`). Si el `PATH` del servicio del runner de `app-inclusion` no incluye `/usr/local/bin`, el bloque falla a propósito (`command -v age` → `::error::`). El primer despliegue a `main` quedaría bloqueado sin que nadie lo previera.
   **Corrección:** agregar un prerrequisito del merge a `main`, a cargo del coordinador: confirmar que el runner de la isla `app-inclusion` resuelve `age`, `gzip` y `mkfifo` con su PATH de servicio (el `.path` del runner, no el PATH de una sesión SSH interactiva). Si no los resuelve, se ajusta el runner antes del merge. El informe de cierre debe decirlo.

3. **Un timeout del arnés tapa el motivo del fallo y deja basura en `/tmp`** (`plan.md:321`). `setTimeout(60)->run()` lanza `ProcessTimedOutException` fuera del `try/finally`, así que no se borra `$dir`. Justo el riesgo nuevo de la r2 es un cuelgue del FIFO, y en ese caso el test dice «timeout» en vez de mostrar la salida.
   **Corrección:** envolver `$proceso->setTimeout(60)->run();` en `try { … } catch (\Symfony\Component\Process\Exception\ProcessTimedOutException $e) { respaldoCifradoLimpiar($dir); throw new RuntimeException('el bloque de respaldo se colgó (FIFO sin lector o sin escritor): '.$proceso->getOutput().$proceso->getErrorOutput(), 0, $e); }`. Así ese caso tiene un mensaje propio.

4. **Datos de salud en claro que pueden quedarse sin plazo** (`plan.md:34-35` y `863-865`). Con la retención por conteo, un `siredic-*.sql` en claro sale solo después de 7 despliegues nuevos. Si se despliega poco, puede quedar meses en el VPS, en tensión con la Ley 21.719. Borrarlo puede seguir fuera de alcance, pero el riesgo no puede quedar oculto.
   **Corrección:** en «Fuera de alcance», exigir que el informe de cierre y el aviso a César digan explícitamente que pueden quedar volcados en claro en `/srv/app-inclusion/repo/respaldos/` hasta que la retención los saque. Hay que dar el comando de inventario de solo lectura (`ls -l /srv/app-inclusion/repo/respaldos/siredic-*.sql /srv/app-inclusion/repo/respaldos/.tmp-*`) y pedir su OK para borrarlos ya.

5. **Leve, sobre una frase del CHANGELOG** (`plan.md:824-826`). La entrada manda a `git show 2be9fde:README.md` (líneas 260-277). Eso funciona solo mientras `2be9fde` siga en la historia de `develop`/`main`, y lo está (es un merge commit). La corrección es de estilo: agregar entre paréntesis «(commit de merge del PR #155)» para que se pueda encontrar aunque cambie la numeración.

CRITICA: OBJECIONES
