# Crítica Codex (codex exec -s read-only), 4-dic, r3 — veredicto literal

1. `plan.md:6` referencia `.superpowers/.../critica-codex-20261204-r3.md`, pero el archivo no existe. Corrección: añadirlo o eliminar la referencia.

2. `plan.md:41` espera salida `1` con `--rojo`, pero `verificar.sh:181-184` devuelve `0` cuando el comando interno falla correctamente. Corrección: esperar `0` y validar en `verificacion.txt` que el comando interno terminó con `exit=1`.

3. El rojo no demuestra “exactamente un test”: sólo busca `Tests: 1 failed` y no identifica el test ni descarta otros errores. `plan.md:41`. Corrección: filtrar el test concreto o exigir resumen exacto y nombre del caso fallido.

4. El control de alcance permite cambios arbitrarios dentro de los cuatro archivos. Por ejemplo, tolera la aserción nueva de `AegisFactoryTest.php:15-16`, aunque no es un simple reemplazo. `plan.md:48-52`. Corrección: comparar contra un diff esperado o una allowlist de hunks exactos.

5. Varias pruebas calculan la ruta y el MOC esperados desde la misma implementación (`Dominio`). Ejemplos: `ObsidianSyncTest.php:226-229,415-417,433,439` y `ObsidianSyncEscritorTest.php:235-245`. Una regresión coordinada en `Dominio.php:15-31` y el escritor pasaría. Corrección: usar una expectativa independiente del contrato.

6. Las integraciones ahora inyectan `duenos` explícitamente (`ObsidianSyncTest.php:141-144`, `ObsidianSyncEscritorTest.php:131-134`), por lo que dejan de probar el fallback de `Configuracion::porDefecto()` (`Configuracion.php:31-36`). Corrección: conservar al menos un caso end-to-end sin `duenos`.

7. El guardián omite symlinks y archivos ilegibles (`SinNombresDeOtraEntidadTest.php:88-92`); además lee `file_get_contents()` fallido como cadena vacía (`:27-30`) y sólo analiza cada línea por separado (`:93-95`). Puede pasar con contenido prohibido en un archivo ilegible, symlink o concatenado entre líneas. Corrección: leer blobs de Git, fallar ante lecturas imposibles y cubrir rutas/symlinks/multilínea.

8. La verificación de secretos es inefectiva: `.gitleaks.toml:10-23` allowlistea todo `tests/`, exactamente el árbol que escanea `plan.md:64`; tampoco revisa historial. Corrección: usar el mismo alcance que CI (`gitleaks dir .` y `gitleaks git ... --log-opts=HEAD`) con una allowlist estrecha.

9. `plan.md:55-58` acepta una prueba flaky conocida y deja registrada una ejecución fallida antes de repetirla. El conflicto está documentado en `ObsidianSyncRestosTest.php:27` y `Sanitizador.php:27`. Corrección: hacer determinista el nombre temporal y exigir una única verificación verde.

10. No hay PHPStan para los cuatro archivos modificados; sólo Pint (`plan.md:60`). La evidencia previa ya muestra errores reales en `ObsidianSyncEscritorTest.php` (`verificacion.txt:233-554`). Corrección: ejecutar PHPStan diferencial o declarar explícitamente esa cobertura fuera del alcance.

11. El bloque remoto (`plan.md:67-70`) no es ejecutable tal cual: `P` sigue siendo un marcador y no tiene salida esperada. Además, no debe pasarse ningún token como argumento o texto registrable por `verificar.sh`. Corrección: parametrizar el PR y usar credenciales ambientales sin imprimirlas.

CRITICA: OBJECIONES
