# Reporte graduar-g5 (constructor)

Siete tareas más la verificación final, un commit local por tarea (sin push):

| Tarea | Commit |
|---|---|
| 1 equivalencias, `Valor`, `SumaDeControl` | ba31f19 |
| 2 URL/conexión/esquema MariaDB, `udt`/`unicas`, TLS `verify-full` | a3ca8f2 |
| 3 `CopiadorAMariaDb` y `PasoCopiaVerificacionMariaDb` | 6fe746c |
| 4 `mariadb-dump`, `ContenedorDePaso`, `PasoVolcadoCorteMariaDb` | 46921bc |
| 5 formato↔motor (validador, schema, `PasoCifradoAge`) | 576ac26 |
| 6 compuerta en MariaDB + `MigracionesPortablesTest` | a1d8bce |
| 7 pasos por motor + guardas de G2 | 5bc8a45 |

Verificación final (todo en `verificacion.txt`): Pest `tests/Generador` 1399 verdes (68 omitidos esperados sin bases), PHPStan 0 errores, Pint verde;
con las tres bases reales `tests/Generador/Graduar/Datos` 321 casos, `SIN-SKIPS: ok`; `ContenedorDePasoRealTest` 4/4 contra Docker real;
`npm --prefix schemas test` 121/121; `red-team-fuzzer` 0 ALTO/0 MEDIO; `universal-pattern-detector` 0 ALTO/0 MEDIO/30 BAJO (sugerencias de diseño, no seguidas).

## Desviaciones del plan (todas anotadas en el commit que las introduce)

- T3: `medida = 0.1 + 0.2` en SQL es numérico y daba `0.3`; el caso usa `0.1::float8 + 0.2::float8`. El cliente de id 0 lleva `creado_en` explícito
  (el fixture MariaDB guarda `timestamp` sin fracción y el `now()` con microsegundos hacía fallar la suma de control, que es lo que debe hacer).
- T6: el motivo de «no es el del scaffold» lleva además `; regenerar el MVP con el scaffold actual antes de graduar` (decisión C3 de César, posterior al texto exacto de la tarea).
  `limpiar()` quita un enlace simbólico dejado como `portabilidad.xml` con `unlink` del enlace (`EscrituraSegura::borrar` se niega a tocar enlaces y habría tapado el motivo real).
  El MVP de los casos de compuerta MariaDB copia el test canónico en el árbol de trabajo (sin commit propio: `git status` está simulado por el ejecutor falso).
- D8' (decisión de César): `sslrootcert` es el único parámetro nuevo de `GRADUAR_ORIGEN_URL`; ruta absoluta a archivo regular legible, fuera del scaffold, sin enlaces (motivo `…: sslrootcert no es válido (…)`).
- Tests: `motivoDe` ya existía en `UrlLocalTest`; el de `ContenedorDePasoTest` se llama `motivoDeContenedor`. `inspeccionDePrueba` mezcla `$cambios` con `null` = borrar clave
  (con `array_replace_recursive` solo no se puede expresar «Tmpfs sin /var/lib/mysql»).

## Pendientes / deuda

- El test `it cada excepción del conmutador nombra un job que existe` sale «risky» en la suite completa; es de antes de este carril.
- Un MVP generado con un scaffold anterior se rechaza hasta regenerarlo (C3). Avisar a dev-96 (formato↔motor, `unicas_verificadas`, `GRADUAR_CORTE_MARIADB_CONTENEDOR`, schema de infra-contabo).
- Pendiente de C4: `VolcadorPgDump` hereda el entorno y G2 no verifica unicidad (carril `graduar-g2-endurece`).
- Consulta de la Tarea 4 (`@@hostname`, `@@datadir`, `@@tmpdir`, `@@log_bin`, InnoDB…) cumple las reglas en `mariadb:11` sin ajustes; anotada en el commit 46921bc.
