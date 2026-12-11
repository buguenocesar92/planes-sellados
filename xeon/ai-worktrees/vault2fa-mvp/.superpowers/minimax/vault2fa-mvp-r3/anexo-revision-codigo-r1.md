1. `verificacion.txt:169`: la verificación final no coincide con el plan. Ejecutó `universal-pattern-detector --with-semgrep --todo .`, cuyo resultado indica `Alcance: todo`, en vez de analizar el diff contra `ba08721`. Corrección: repetir la cadena usando exactamente `universal-pattern-detector --with-semgrep . --base ba08721` y registrar esa salida con código 0.

2. `ops/preflight.sh:47-52`: el extractor solo reconoce variables YAML con forma `PGHOST: valor`; no reconoce el formato válido de Compose `- PGHOST=valor`. Un servicio protegido podría declarar ahí un destino remoto y, si existe antes un servicio sombra con formato de mapa, la puerta solo juzgaría el sombra y aprobaría el remoto. Corrección: hacer que `declaraciones()` procese también entradas `KEY=VALUE` dentro del `environment` de cada servicio, y añadir un caso Bats que demuestre que ese destino remoto sigue bloqueado.

3. `.github/workflows/desplegar.yml:78-83`: si `docker run` falla, `set -e` termina el paso antes de `rm -f`, dejando el archivo con el token en el runner. Corrección: instalar inmediatamente un `trap` de salida que borre `env_token` (manteniendo el borrado explícito como limpieza temprana) y verificar esa ruta de error.

VEREDICTO: CAMBIOS
1. `verificacion.txt:169`: la verificación final no coincide con el plan. Ejecutó `universal-pattern-detector --with-semgrep --todo .`, cuyo resultado indica `Alcance: todo`, en vez de analizar el diff contra `ba08721`. Corrección: repetir la cadena usando exactamente `universal-pattern-detector --with-semgrep . --base ba08721` y registrar esa salida con código 0.

2. `ops/preflight.sh:47-52`: el extractor solo reconoce variables YAML con forma `PGHOST: valor`; no reconoce el formato válido de Compose `- PGHOST=valor`. Un servicio protegido podría declarar ahí un destino remoto y, si existe antes un servicio sombra con formato de mapa, la puerta solo juzgaría el sombra y aprobaría el remoto. Corrección: hacer que `declaraciones()` procese también entradas `KEY=VALUE` dentro del `environment` de cada servicio, y añadir un caso Bats que demuestre que ese destino remoto sigue bloqueado.

3. `.github/workflows/desplegar.yml:78-83`: si `docker run` falla, `set -e` termina el paso antes de `rm -f`, dejando el archivo con el token en el runner. Corrección: instalar inmediatamente un `trap` de salida que borre `env_token` (manteniendo el borrado explícito como limpieza temprana) y verificar esa ruta de error.

VEREDICTO: CAMBIOS
