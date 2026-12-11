# hefesto-app-ferreteria — cierre (6-dic-2026) — PUBLICADO, 3 PRUEBAS EN ROJO POR DECISION

Repo: Hefesto-spa/hefesto-app-ferreteria
Estado inicial: rama feature/cierre-ci con PR #1 abierto y CI en rojo («Composer could not find a composer.json
file»; typecheck web roto). 53 cambios del carril anterior SIN COMMITEAR, con 135 «fallos conocidos» y 7 directorios
excluidos: se descartaron la lista, comparar-fallos.php y suite-api.sh (los excludes de phpunit.xml eran solo
deduplicación de suites y se conservan). La suite nunca se había ejecutado (docs/10).
Qué hice: reproduje la suite con PostgreSQL 18.6 efímero y rol sin SUPERUSER/BYPASSRLS (83 pruebas: sin migrar,
70 errores por «ferreterias does not exist»; migrada, 72 únicas en rojo), clasifiqué y arreglé; corregí la web
(typecheck verde); CI con el patrón de optica + paso de migraciones.
PR: #1 https://github.com/Hefesto-spa/hefesto-app-ferreteria/pull/1   Merge develop: c1c47a49
Release: #2 https://github.com/Hefesto-spa/hefesto-app-ferreteria/pull/2   Release main: 8e41c628
CI: Gitleaks ✓, Nuxt typecheck ✓, CodeQL ✓, API PHPUnit ✗ solo por las 3 deliberadas: «Tests: 85, Assertions: 182,
Errors: 3» (run 47672035536 y el de la release).
Producción: no despliega desde GitHub (solo ci.yml).

## Clasificación
(a) Defectos reales del código:
- Rutas sin el prefijo api/v1 (routes/web.php, docs/09, callback OIDC y healthcheck lo esperan). bootstrap/app.php
  las registra con prefix('api/v1').
- ResolutorDePrecios::subtotal(): método llamado sobre el string de aEscala() (ninguna venta funcionaba) y cantidad
  escalada sin devolver a su escala. TDD: SubtotalDeRenglonTest (rojo → verde).
- Cantidad::comparar() sin alinear la escala (10 contra 10.00 daba -1).
- Cantidad::alineadoCon() leía $otro inexistente (arreglado por el carril anterior; verificado y adoptado).
- Caja::arqueear(), typo (ídem).
- ferreteria:verificar-aislamiento: ->cantidad sobre el array de DB::select() → selectOne.
- Migraciones 000002 (FK antes de la PK) y 000014 (use/comillas) no corrían (carril anterior; verificado).
(b) Pruebas mal construidas:
- El harness no fijaba el contexto de ferretería (55 errores con RLS real). FerreteriaStub fija el contexto de
  sesión y tearDown lo limpia. La CI migra antes de la suite (las pruebas no usan RefreshDatabase).
- La «librería numérica con bugs» era en parte la prueba: un pie son 3048/10000 m, no 3048/1000000.
- MatrizDeVariantesTest: la matriz nunca se creaba; esperaba una ValidationException que Laravel convierte en 422;
  entraba como bodeguero, que según docs/03 no administra catálogo (403).
- AislamientoDeDatosTest: una consulta sin uso fallaba antes de declarar la excepción esperada; faltaba APP_KEY.
(c) Decisión de negocio, 3 en rojo con comentario en tests/Feature/Catalogo/MatrizDeVariantesTest.php:
- test_la_bolsa_de_cemento_se_convierte_en_kilos, test_dos_unidades_de_familias_distintas_no_se_pueden_convertir,
  test_la_conversion_usa_el_factor_declarado_y_no_un_numero_magico. Todas fallan con
  «duplicate key value violates unique constraint "unidades_medida_unica_base"».
  PREGUNTA: la migración 000002 admite UNA sola unidad base por ferretería; docs/02 y ConversorDeUnidades describen
  una base POR FAMILIA (kilo, metro, litro) y un error unidades_incompatibles entre familias. ¿Una base por familia
  (el índice pasa a ser por familia) o una sola base (sobran esas pruebas y ese error)?

## Qué quedó a medias
- Las 3 pruebas (c), a la espera de la decisión.
- laravel/tinker sigue en composer.json (el encargo decía que se había quitado; no es así en este repo).
- docs/10 sigue diciendo «0 pruebas corridas»: no se actualizó.
- web/routes: el comentario de routes/web.php dice que el permiso insuficiente responde 404, pero la API responde
  403 (lo vi en las pruebas de catálogo). No se tocó: no hay prueba que lo pida.
