# seg-juana — el test de minimización del CSV no depende del azar de Faker

Worktree `/home/cesar/ai-worktrees/seg-juana`, rama `bugfix/flake-juana-exportar` desde `origin/develop` @ `4186de02`. Sin push. Desbloquea el CI de todos los PR: falló en #392 el 30-nov y antes en #385.

## Diagnóstico

- `tests/Feature/ExportarHistoricoTest.php:92-112` («no exporta ningún dato del denunciante») crea un incidente con `reportado_por = 'Juana Pérez'`, teléfono `+56911111111` y RUT `11111111-1`. Después afirma que el CSV **no contiene** `Juana`, `56911111111` ni `11111111`.
- El resto de los campos los pone `database/factories/IncidenteFactory.php` con Faker:
  - `direccion` = `fake()->streetAddress()` (`:33`). Con el locale del proyecto puede generar calles como «Juana Ross».
  - `descripcion` = `fake()->sentence()` (`:32`).
  - `latitud` y `longitud` son decimales aleatorios (`:36-37`).
- La dirección sí sale en el CSV (`:73` lo afirma en otro test). Cuando Faker elige una calle con «Juana», el test falla sin que haya ninguna fuga. Es un falso rojo, intermitente.
- La aserción es correcta y **no** se debilita: lo que se arregla es el dato de prueba.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se cambian los datos de un test.

## Tarea 1 — Reproducir con semilla y arreglar con centinelas imposibles

1. **Reproducción (rojo).** Test nuevo en `tests/Feature/ExportarHistoricoTest.php`, junto al original: «(flake) con la semilla que genera una calle "Juana", el test original fallaba».
   - Buscar una semilla `N` con la que `fake()->streetAddress()` contenga «Juana» con el locale del proyecto. Por ejemplo, con un script de tinker que recorra semillas: `fake()->seed($n); fake()->streetAddress()`. Anotar `N` y la dirección generada en `reporte.md`.
   - Si ninguna semilla de 0 a 100 000 lo produce, probar con `descripcion` (`sentence()`) y con la latitud o longitud que contengan `11111111`. Si nada lo reproduce, detenerse y escribirlo en `reporte.md`.
   - El test fija `fake()->seed(N)` y crea el incidente **exactamente** como el test original hoy. Afirma que el CSV contiene «Juana» en la dirección, o sea que la aserción original fallaría. Este test documenta la causa, y **se borra** en el paso 3 junto con el arreglo. Registrar su rojo y su verde:
     - `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-juana 1 --rojo '<Pest de ExportarHistoricoTest.php>'` con el test original modificado para usar `fake()->seed(N)` al inicio, de modo que falle **de forma determinista**. Registrar esa corrida como rojo.

2. **Arreglo:**
   - En «no exporta ningún dato del denunciante», cambiar los datos del denunciante por centinelas que ni Faker ni las coordenadas pueden producir:
     - `reportado_por` = `'Zqxwvt Ñandúbaycolorado'` (nombre inexistente);
     - `reportante_telefono` = `'+56900000017'`;
     - `reportante_rut_norm` = un RUT válido de 8 dígitos, distinto de cualquier coordenada (las coordenadas llevan 7 decimales) y sin repeticiones triviales. Calcúlalo con `RutHelper` y fíjalo literal.

     Las aserciones `not->toContain(...)` pasan a esos centinelas: el nombre completo y su apellido, el teléfono sin `+` y los 8 dígitos del RUT.
   - Además, fijar en el `create([...])` los campos del factory que salen en el CSV y pueden traer texto aleatorio: `direccion` (por ejemplo `'Av. Consistorial 123'`), `descripcion` y `latitud`/`longitud` con valores literales. Así el test no depende de Faker para nada que llegue al CSV.
   - **No** se toca `ExportarHistorico`, el factory ni ninguna otra aserción del archivo.

3. **Verde.** Mantener `fake()->seed(N)` al inicio del test arreglado: con la semilla que antes fallaba, ahora pasa. Borrar el test auxiliar del paso 1 y dejar en el comentario del test la semilla y la causa en una línea. Correr el archivo 20 veces seguidas sin semilla fija, para demostrar la estabilidad: `for i in $(seq 1 20); do <Pest del archivo> || exit 1; done`.

Verificación:
- `verificar.sh seg-juana 1 '~/bin/carga-segura seg-juana-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-juana tests/Feature/ExportarHistoricoTest.php'`
- `verificar.sh seg-juana 1 'git diff --exit-code 4186de02 -- app database'`

Commit: `test(exportar): el test de minimización usa centinelas que Faker no puede generar (flake «Juana»)`.

## Verificación final

- `verificar.sh seg-juana final '<el Pest del archivo>'`
- `verificar.sh seg-juana final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

Sin vendor: `~/bin/carga-segura seg-juana-composer -- composer install --no-interaction --prefer-dist`. No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**.

## Fuera de alcance

Código de la app, el factory, otros tests, push, PR y merge.

## Crítica del plan

Arreglo de un test intermitente; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
