# hefesto-app-panaderia — cierre (6-dic-2026) — PUBLICADO, 1 PRUEBA EN ROJO POR DECISION

Repo: Hefesto-spa/hefesto-app-panaderia
Estado inicial: rama feature/cierre-ci con PR #1 abierto y CI en rojo («Composer could not find a composer.json
file»). El esqueleto del carril anterior (artisan, public/index.php, lock, install-ci.sh) estaba SIN COMMITEAR en el
worktree: no estaba hecho en el remoto. Se descartaron fallos-conocidos.txt, comparar-fallos.php y suite-api.sh
(daban verde en falso).
Qué hice: reproduje la suite con PostgreSQL 18.6 efímero y rol sin SUPERUSER/BYPASSRLS (42 pruebas, 27 errores,
1 fallo, 3 risky), clasifiqué cada fallo y arreglé las causas; corregí el typecheck web; CI con el patrón de optica
(install-ci.sh, PHP 8.4, rol real, npm ci).
PR: #1 https://github.com/Hefesto-spa/hefesto-app-panaderia/pull/1   Merge develop: c0534e30
Release: #2 https://github.com/Hefesto-spa/hefesto-app-panaderia/pull/2   Release main: 52a71e25
CI: Gitleaks ✓, Nuxt typecheck ✓, API PHPUnit ✗ por 1 sola prueba (deliberada): «Tests: 44, Assertions: 93,
Failures: 1» (run 47670553218 y el de la release).
Producción: no despliega desde GitHub (solo ci.yml). Para desplegar: construir la imagen de deploy/ a mano.

## Clasificación (31 pruebas en rojo)
(a) Defectos reales del código, con TDD:
- RegistroDeMovimiento sumaba otra vez la entrada que origina un lote. RegistradorDeTanda e InventarioController
  crean el lote con saldo completo → el saldo quedaba al doble → CHECK cantidad_disponible <= cantidad_inicial.
  En producción, registrar una tanda o una compra con lote fallaba. Prueba nueva: EntradaQueOriginaUnLoteTest
  (rojo → fix → verde). Explicaba 22 fallos.
- Articulo::vigencia() era belongsTo (articulos.vigencia_id no existe; la llave es vigencias.articulo_id): la
  merma automática nunca corría. Pasa a hasOne.
(b) Pruebas mal construidas (el código cumple la regla de la base):
- cargarStock() escribía en el contexto de otra panadería y sin tenant_id a granel (RLS lo rechaza).
- Lotes vencidos «producidos hoy» (la base exige vencimiento >= producción).
- esperarFalloDeBase() sin SAVEPOINT (el error abortaba la transacción) y sin contar la aserción (3 risky).
- Entrada sobre un lote completo; crearReceta() nunca creaba una receta vacía; faltaba APP_KEY de pruebas.
(c) Decisión de negocio, en rojo con comentario en la prueba:
- tests/Feature/Recetas/RendimientoDeRecetaTest.php::test_una_receta_sin_ingredientes_no_produce_nada:
  CalculadoraDeRendimiento informa el rendimiento DECLARADO (40) para una receta sin ingredientes y la prueba espera
  0. RegistradorDeTanda ya rechaza la receta vacía. PREGUNTA: ¿qué rendimiento muestra la calculadora para una
  receta vacía, el declarado o 0?

## Qué quedó a medias
- La prueba (c) de arriba, a la espera de la decisión.
- laravel/tinker sigue en composer.json (el encargo decía que se había quitado; no es así en este repo).
- Dependabot avisa de 5 vulnerabilidades (4 moderadas, 1 baja) en la rama por defecto: no revisadas en este carril.
