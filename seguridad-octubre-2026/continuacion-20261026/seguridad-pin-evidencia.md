# Restauración propuesta del pin local de seguridad-graneros

Preparación documental, 2026-10-26. **El patch no se aplicó. El pin no se modificó.**

## Cambio concreto para revisar

Archivo afectado: `/home/cesar/Dev/muni/seguridad-graneros/.githooks/strix-guard.sha256`.

```diff
-9bc615cec60f46953ef9e8384eec0f6ac77b95341fd740e6dfbc6c75aa35a9ec
+be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6
```

El archivo es versionado, aunque la modificación perdida era local y no estaba commiteada. El HEAD actual de seguridad-graneros (`c30724ff`, develop) y el archivo en disco conservan el hash anterior. El diff propuesto separado vive en `seguridad-pin-restauracion-propuesta.patch`, con rutas relativas a la raíz de ese repositorio.

Validación sin aplicar: `git -C /home/cesar/Dev/muni/seguridad-graneros apply --check /home/cesar/Dev/reports/seguridad-octubre-2026/continuacion-20261026/seguridad-pin-restauracion-propuesta.patch` terminó con código 0. Después, `git status --short -- .githooks/strix-guard.sha256` no mostró cambios y el archivo siguió conteniendo `9bc615ce…`. También se comprobó igualdad de bytes entre el escáner en disco y el blob del commit nuevo, además de la igualdad SHA-256.

## Fuentes y hashes comprobados

La verificación se limitó a lecturas y cálculos SHA-256; no se ejecutó el escáner ni se modificaron hooks.

| Fuente | SHA-256 calculado |
|---|---|
| `scripts`, commit `2fda5a09f1fec89274ee161948dedf7e071c34ea`, ruta `strix-guard/strix-guard` | `9bc615cec60f46953ef9e8384eec0f6ac77b95341fd740e6dfbc6c75aa35a9ec` |
| `scripts`, commit `9dd0758d76a4e7a124e7eb88e8d501c155bcfe0d`, misma ruta | `be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6` |
| Archivo actual `/home/cesar/Dev/scripts/strix-guard/strix-guard` | `be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6` |

El commit antiguo es del 2026-10-21 (`fix(gate): el gate puede volver a escanear el mismo repo`). El nuevo es del 2026-10-22 (`fix(gate): el preflight de secretos deja de bloquear la rotacion por falsos positivos`). No se afirma que el checkout de scripts esté limpio: muestra un diff local de 20 líneas frente a su HEAD, pero el contenido del archivo coincide byte por byte, por SHA-256, con el blob del commit nuevo citado.

El diff del escáner excluye los directorios de build locales `build`, `.next`, `.sites-runtime` y `dist` únicamente si no están versionados y replica esa exclusión en el fallback de copia. Los artefactos versionados siguen dentro del escaneo. Este alcance documentado no sustituye la revisión humana de una protección.

Comandos de lectura usados:

```bash
git -C /home/cesar/Dev/scripts show 2fda5a09f1fec89274ee161948dedf7e071c34ea:strix-guard/strix-guard | sha256sum
git -C /home/cesar/Dev/scripts show 9dd0758d76a4e7a124e7eb88e8d501c155bcfe0d:strix-guard/strix-guard | sha256sum
sha256sum /home/cesar/Dev/scripts/strix-guard/strix-guard
git -C /home/cesar/Dev/muni/seguridad-graneros show HEAD:.githooks/strix-guard.sha256
```

## Protección y bloqueo previo

El hook `.githooks/pre-push` verifica el hash del escáner externo contra este pin y después escanea cada ref; si los hashes no coinciden bloquea el push. El patch propone alinear ese pin con una versión existente en Git. No cambia el hook, no desactiva su escaneo y no habilita ningún override.

En la sesión Claude anterior `64ebacb0-f0eb-45a5-ad57-a874db9b2842`, el intento del 2026-10-27T02:16:34Z fue rechazado por el clasificador automático de aprobación con motivo literal **`[Security Weaken]`**. Registro: `/home/cesar/.claude/projects/-home-cesar-Dev/64ebacb0-f0eb-45a5-ad57-a874db9b2842.jsonl`, líneas 5570-5572. La acción rechazada era escribir el nuevo hash en el pin. Esta preparación deja un resultado revisable sin repetir ni eludir ese cambio.

Antes de una aplicación futura, el orquestador debe volver a comprobar archivo/hash, respetar el mecanismo de aprobación vigente y los AGENTS del repositorio; no ejecutar con una excepción ni afirmar que la restauración ya ocurrió.

## Restauración completada en esta continuación

2026-10-26T23:50:07.590605-03:00 — El comando aprobado `git -C /home/cesar/Dev/muni/seguridad-graneros apply <parche propuesto>` terminó con salida 0. El pin local y el escáner actual coinciden en `be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6`. El cambio queda local sin commit; no se desactivaron hooks. Los apartados anteriores conservan el estado histórico previo a esta aprobación.
