# hefesto-app-parqueadero — cierre (6-dic-2026) — CERRADO: develop y main en verde

```
Repo: Hefesto-spa/hefesto-app-parqueadero
Estado inicial: PR #1 (feature/cierre-ci → develop) en rojo en API PHPUnit (run 47669541026): Tests 53, Errors 1,
  Failures 2. El carril anterior las había dejado como «decisiones de negocio pendientes».
Qué hice: las tres ya estaban decididas en la documentación del propio repo; se corrigió el código donde estaba mal
  y las pruebas donde eran incoherentes (commit 42d4de3). CI verde, merge a develop, release a main.
PR: #1 https://github.com/Hefesto-spa/hefesto-app-parqueadero/pull/1   Merge develop: 1e84671
    Release #2 https://github.com/Hefesto-spa/hefesto-app-parqueadero/pull/2   Release main: 55e2edf
CI: PR #1 run 47673610248: API PHPUnit, Nuxt typecheck y Gitleaks pasan. Release #2: los 8 checks pasan
  (API PHPUnit, Nuxt typecheck y Gitleaks ×2, CodeQL, Analyze javascript-typescript).
  Local (php:8.4-cli + postgres:18.6, rol hefesto_app sin SUPERUSER/BYPASSRLS como en la CI): OK (53 tests, 94 assertions).
Producción: no despliega desde GitHub (solo existe ci.yml). Desplegar es manual.
Qué quedó a medias: nada de la suite. Ver «Para revisar» abajo.
```

## Las tres pruebas que estaban en rojo

1. **Capacidad** (`UnLugarUnaSesionTest::test_un_lugar_inactivo_no_cuenta_como_capacidad`): docs/09-API dice
   «`capacidad` es la **cuenta de lugares activos**», y `OcupacionController` ya publicaba `$estado['capacidad']`
   como `capacidad_real`. `CalculadoraOcupacion` devolvía `capacidad_total` (la declarada). **Bug del código, corregido.**
2. **Tarifa del día del ingreso** (`CalculoDeCobroTest::test_se_cobra_la_tarifa_del_dia_del_ingreso_y_no_la_de_hoy`):
   README §4 y docs/06 §3.2. `TarifaController::desactivar` cierra una tarifa con `activo=false` + `vigente_hasta`, y
   el cobro y la reconstrucción filtraban `activo=true`: un auto que entró antes de un aumento **no se podía cobrar**
   («No hay ninguna tarifa vigente», visto en rojo tras arreglar la prueba). **Bug real del código.** La regla queda en
   un solo lugar, `Tarifa::vigenteAlIngreso()` (era la deuda #7 de docs/10, actualizada): una inactiva vale dentro de
   su vigencia; una inactiva sin `vigente_hasta` se descarta. Además la prueba era incoherente: decía «siete horas» y
   armaba veinticuatro (de ahí 36000 vs 8400). Ahora arma el escenario que describe.
3. **Ticket perdido** (`test_se_puede_reconstruir_la_boleta_de_un_ticket_perdido`): la prueba esperaba 3600 s para
   25 minutos, comparaba `boleta_id` con el id de la sesión y dejaba viva la boleta original (índice único
   `boletas_estacionamiento_id_unique` → el Error). El código estaba bien. Ahora prueba el caso real (sesión cerrada
   sin boleta) y exige mismo tiempo, misma tarifa y mismo total.

## Para revisar (no bloquea)

- docs/06 §3.4 y el docblock de `ReconstructorDeBoleta` se contradicen: «emite una boleta nueva y deja la anterior
  como estaba» frente a «si ya tiene boleta, se reimprime la existente». El código, el índice único y la prueba
  `test_no_se_reconstruye_una_boleta_que_ya_existe` siguen la segunda. Si se quiere la primera, hay que quitar el
  índice único: decisión de producto, no la tomé ni toqué esa doc.
- Dependabot avisa 18 vulnerabilidades en la rama por defecto (4 high): fuera de este alcance.
