# Plan

Validar el servidor que se hornea en el APK firmado de la app de terreno, para que un lanzamiento manual del workflow no pueda producir un APK de release que hable con un host arbitrario.

## Diagnóstico

Auditoría de la integración R8 (21-nov), punto informativo: `.github/workflows/apk.yml` (~204 y ~216) hornea en el APK firmado de release el valor de la entrada `servidor` del lanzamiento manual, sin validar que sea `https` ni que el host sea el municipal. La subida nativa del rastro compara contra ese valor horneado, así que un valor erróneo deja el APK hablando con otro host (con el token del patrullero). Confirma las líneas reales en esta rama.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una validación en el workflow.

## Tarea 1

- Antes de compilar, un paso del workflow valida la entrada `servidor` (pasada por `env:`, nunca interpolada en `run:`): debe ser `https://` y su host debe ser exactamente `seguridad.municipalidadgraneros.cl` o un subdominio explícitamente listado en el propio workflow para pruebas; cualquier otro valor hace fallar el trabajo con un mensaje claro. Si el valor viene vacío, se usa el servidor de producción por omisión.
- Test `node --test` en `tests/js/` (patrón de `apk-minificado.test.js`) que lea `apk.yml` y fije: la entrada se pasa por `env:`, existe el paso de validación antes de la compilación, y la validación rechaza `http://`, un host ajeno y un subdominio no listado (extrae la expresión o el guion de validación y pruébalo con esos casos).

Verificación:

```bash
bash "$S/verificar.sh" apk-servidor-validado 1 --rojo 'node --test tests/js/apk-minificado.test.js'
bash "$S/verificar.sh" apk-servidor-validado 1 'node --test tests/js/*.test.js'
```

Commit: `ci(apk): el servidor horneado en el APK firmado debe ser el municipal y por https`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" apk-servidor-validado final '<comando>'`:

```bash
node --test tests/js/*.test.js
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Una línea al CHANGELOG.

## Fuera de alcance

- Cambiar el servidor de producción o la firma.

PLAN_LISTO
