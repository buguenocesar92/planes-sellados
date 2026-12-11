# Crítica Codex (codex exec -s read-only), 4-dic, r4 — veredicto literal

1. `.superpowers/minimax/obsidian-fixture-ficticio-r4/plan.md:6` cita `critica-codex-20261204-r4.md`, pero ese archivo no existe. Corrección: crearlo antes de sellar el plan o eliminar la referencia.

2. `.superpowers/.../r4/plan.md:69-70` valida evidencia de `r1`, no la de `r4`. Además, `.superpowers` está ignorado (`.gitignore:54`), por lo que esa evidencia puede ser obsoleta o alterada sin detectarse. Corrección: validar el bloque del slug r4 contra su espejo, o eliminar este paso y depender del rojo reproducido en `:75`.

3. El guardián no cubre todo lo que afirma: `tests/Generador/SinNombresDeOtraEntidadTest.php:27-30` convierte un fallo de lectura en cadena vacía; `:88-95` omite symlinks y archivos ausentes; `:93-95` solo analiza cada línea. También deja fuera nombres de rutas y contenido dividido entre líneas. Corrección: leer blobs de Git, fallar ante lecturas imposibles, inspeccionar rutas/symlinks y compactar el archivo completo además de validar excepciones por línea.

4. Los tests de integración fuerzan `duenos`: `tests/Generador/ObsidianSyncTest.php:141-144` y `tests/Generador/ObsidianSyncEscritorTest.php:131-134`. Por tanto, una regresión en el fallback de `Configuracion::porDefecto()` no afectaría esos tests. Además, `ObsidianSyncClasificadorTest.php:195-201` compara contra `Configuracion::porDefecto()` y puede aceptar un valor incorrecto. Corrección: añadir un caso end-to-end sin `duenos` y afirmar el resultado conocido independientemente de la implementación.

5. Varias expectativas derivan la ruta/MOC esperados de la misma implementación: `ObsidianSyncTest.php:226-229,415-417,433,439` y `ObsidianSyncEscritorTest.php:235-245,282-285,458-466`. Un cambio coordinado en `Dominio` y el escritor pasaría. Corrección: probar el contrato de carpetas/MOCs con expectativas independientes y probar por separado que el escritor respeta ese contrato.

6. `.superpowers/.../r4/plan.md:82-86` solo restringe algunos tokens y cuenta apariciones de `file_get_contents`/`@return`; permite cambios arbitrarios en aserciones, datos y lógica dentro de los cuatro archivos. Corrección: comparar contra un diff esperado o hashes exactos de los blobs modificados. El `HEAD` fijo de `:68` oculta esta debilidad, no la resuelve como control reutilizable.

7. `.superpowers/.../r4/plan.md:98` no replica CI (`.github/workflows/ci.yml:469-477`): omite `gitleaks dir .` y el segundo escaneo no fija una configuración sin la allowlist de `.gitleaks.toml:10-23`. Corrección: ejecutar explícitamente el escaneo del árbol y del historial con la configuración de CI, y un escaneo estricto con configuración explícita sin `tests/` allowlisteado.

8. El plan acepta un flaky conocido: `.superpowers/.../r4/plan.md:89-92`, `tests/Generador/ObsidianSyncRestosTest.php:25-29` y `generador/Obsidian/Sanitizador.php:27`. Una ejecución verde no demuestra estabilidad y una roja bloquea sin distinguir regresión de colisión aleatoria. Corrección: hacer determinista el nombre temporal o excluir esa colisión antes de aceptar la evidencia.

9. Las verificaciones T2.3–T2.5 solo exigen código de salida 0 (`.superpowers/.../r4/plan.md:87-89`), no ausencia de warnings ni número esperado de tests. La evidencia previa ya muestra `4 warnings` con `exit=0` (`.superpowers/minimax/obsidian-fixture-ficticio-r3/verificacion.txt:83-99`). Corrección: exigir el resumen exacto esperado y cero warnings/omitted/skipped.

10. El bloque remoto (`.superpowers/.../r4/plan.md:101-105`) depende de un push y PR que el plan no crea ni verifica antes; además, `gh pr checks --watch` puede esperar indefinidamente. Corrección: declarar el PR y `headRefOid` como precondiciones verificables y añadir timeout/política de salida para la espera.

No ejecuté tests ni red.

CRITICA: OBJECIONES
