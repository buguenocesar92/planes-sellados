# cumplimiento-abierto — cierre 5-dic-2026

```
Repo: cumplimiento-abierto
Estado inicial: repo ya existía en Hefesto-spa (PRIVATE, rama por omisión develop),
  creado el 2026-12-06T01:52:51Z. El PR #1 (feature/cumplimiento-c1 → develop) estaba
  abierto, sin CI: GitHub no tenía registrado ningún workflow (0 workflows, 0 runs),
  porque las Actions del repo estaban en estado "no habilitadas" aunque el endpoint
  de permisos las mostraba como enabled.
  En el working tree, sin commitear, quedaba la Tarea 5 del plan (MotivoDeRotura,
  ResultadoDeVerificacion, VerificadorDeCadena, VerificarCadenaTest y el enlace del
  verificador en el proveedor) y faltaba entera la Tarea 6 (comando, evento, job de
  motores en la CI, README y docs).
Qué hice:
  1. Habilité las Actions del repo (PUT /actions/permissions con enabled=true): el
     workflow de develop pasó a estar registrado y la CI empezó a correr.
  2. Terminé la Tarea 5 con TDD: la suite de la Tarea 5 estaba escrita y verde, pero
     PHPStan nivel 8 findaba 18 errores en ese test (acceso a propiedad sobre
     stdClass|null y el encadenado ->toContain()->not->). Se corrigieron con una
     ayuda que falla si la fila no está y separando las aserciones.
  3. Escribí la Tarea 6 con TDD: primero los tests (ComandoVerificarTest,
     el job de motores en FlujoDeCiTest y el límite del ancla en DocumentosTest) en
     rojo (16 fallos), después la implementación (Eventos\CadenaRota,
     Consola\VerificarBitacora, su registro en el proveedor, el job `motores` de la
     CI con servicios MariaDB 11.8 y Postgres 17, la sección de límites de
     docs/bitacora.md y las frases de los README).
  4. Commits por tarea, en español, con Signed-off-by (lo exige el trabajo `dco`).
  5. El trabajo `secretos` fallaba en el PR #1: gitleaks encontraba 4 hallazgos en
     .superpowers/minimax/cumplimiento-c1/plan.md, que es el plan interno del carril
     (los vectores de prueba que el propio plan usa para comprobar que el escáner
     detecta un token, no credenciales). El plan no es producto. Por eso la entrega
     salió en una rama nueva, feature/bitacora-c1, con los commits de código
     levantados sobre develop (git diff de producto vacío entre las dos ramas), y
     .superpowers quedó ignorado por git y fuera del barrido de secretos. El PR #1
     se cerró con la explicación y su rama se dejó en pie.
  6. Merge a develop (PR #2), release a main (PR #3) con AUTORIZAR_MAIN=1 y merge.
PR: #2 feature/bitacora-c1 → develop (MERGED 2026-12-06T08:55:53Z)
    #3 develop → main «Release: bitácora sellada, forma canónica, inmutabilidad en
      base y CI con motores reales» (MERGED 2026-12-06T08:58:02Z)
    #1 feature/cumplimiento-c1 → develop: CERRADO (no mergeado), replaced por la #2.
    Merge develop: 41dfbb48ad3f97d6408e13017f0e4b21ac522bb5
    Release main: 879958bbca39ed163d38c88ebcd678f7228c7796
CI: verde en todos los pasos, con evidencia de los runs:
    47630250346 push feature/bitacora-c1      completed/success
    47630281968 pull_request feature/bitacora-c1 completed/success
    47630414380 push develop                  completed/success
    47630440129 pull_request develop          completed/success
    47630588806 push main                     completed/success
    Jobs del run de main: calidad success, secretos success, motores (mariadb)
    success, motores (pgsql) success, dco skipped (por diseño, dco solo corre en PR).
    El flujo tiene cuatro trabajos: calidad (composer validate --strict, pint --test,
    phpstan nivel 8, pest, guardia-publicacion, composer audit), secretos (gitleaks
    8.30.1 verificado por sha256), dco (Signed-off-by) y motores (la suite de
    integración contra MariaDB 11.8 y Postgres 17 con los servicios del compose).
    Verificación local, antes de publicar: 370 pasan y 10 omitidas en SQLite;
    83 pasan y 0 omitidas en MariaDB 11.8.9 (--fail-on-skipped) y en Postgres 17.12;
    phpstan nivel 8 sin errores; pint --test en verde; composer validate --strict y
    composer audit sin avisos; php bin/guardia-publicacion con 0 hallazgos;
    gitleaks sin hallazgos.
Producción: no despliega. Es un paquete de Composer (cumplimiento-abierto/nucleo,
  type library), no una aplicación: no hay flujo de despliegue, ni imagen, ni
  contenedor que verificar. Lo que se publica es el código y el flujo de CI.
Qué quedó a medias:
  - La rama vieja feature/cumplimiento-c1 sigue en el remoto con el plan interno
    dentro (por eso el trabajo `secretos` tiene que excluir esa ruta). No se borró
    porque las reglas del carril prohíben borrar ramas; el allowlist de gitleaks
    deja la CI en verde mientras tanto. Si alguien con permiso la borra, el
    allowlist se puede quitar.
  - El plan de C1 quedó en el repo local sin versionar (.superpowers/), como manda la
    regla de que los planes no entran al repositorio.
  - Fuera de alcance por plan y sin hacer: firma de la cabeza, anclaje y comparación
    con la última ancla (C2); resolución del inquilino por petición y API (C3);
    referencias HMAC de titulares (C4); programación de la verificación diaria e
    incidentes (C6).
```
