# req-datapy-ci-test — el test del CI del núcleo acepta `uv run --no-sync`

## Diagnóstico
- PR #143 (`feature/req-datapy`) falla en «Pint + Pest» con un solo test de 1466:
  `tests/Generador/CiDelNucleoTest.php:200`, «data-py corre al integrar en develop y por calendario, con uv de la imagen base y pip-audit».
- La rama cambió `.github/workflows/data-py.yml` a propósito: `uv sync --locked --extra requerimientos` (línea 67) y luego
  `uv run --no-sync <herramienta>` (líneas 70–85), para que `uv run` no vuelva a sincronizar y borre el extra `requerimientos`.
- `ordenesDe()` (línea 71) une los `run:` con saltos de línea y el test busca subcadenas: `'uv sync --locked'` sigue
  calzando, pero `'uv run mypy'` y `'uv run pip-audit'` ya no existen. El workflow es el correcto; el test quedó atrás.

## Patrones de diseño (Refactoring Guru)
No amerita patrón: es una corrección de tres aserciones de un test existente, sin código de producción ni
estructura nueva. Introducir un patrón sería sobreingeniería.

## Tarea 1
Actualizar solo las aserciones de las líneas 199–201 de `tests/Generador/CiDelNucleoTest.php` para que exijan lo que el
workflow hace ahora, sin aflojar el test:

```php
    $pasos = pasosDe($workflow, 'calidad');
    expect(ordenesDe($pasos))->toContain('uv sync --locked --extra requerimientos')
        ->toContain('uv run --no-sync mypy')
        ->toContain('uv run --no-sync pip-audit');
```

Tests de aceptación (con `verificar.sh`):
- Rojo previo: `bash $S/verificar.sh req-datapy-ci-test 1 --rojo './vendor/bin/pest tests/Generador/CiDelNucleoTest.php --filter="data-py corre"'` ANTES del cambio (debe fallar).
- Verde: `bash $S/verificar.sh req-datapy-ci-test 1 './vendor/bin/pest tests/Generador/CiDelNucleoTest.php'` (todo el archivo en verde).
- `bash $S/verificar.sh req-datapy-ci-test final './vendor/bin/pint --test tests/Generador/CiDelNucleoTest.php'`.

Commit: `git commit --only -m "test(ci): el test del núcleo exige uv run --no-sync en data-py" -- tests/Generador/CiDelNucleoTest.php`

## Fuera de alcance
- No tocar `.github/workflows/data-py.yml` ni ningún otro archivo.
- No correr la suite completa (el Xeon está cargado): solo el archivo del test.
- Prohibido exportar o subir `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`. Sin push.
- Sin `Co-Authored-By` ni atribución a IA en el commit.

PLAN_LISTO
