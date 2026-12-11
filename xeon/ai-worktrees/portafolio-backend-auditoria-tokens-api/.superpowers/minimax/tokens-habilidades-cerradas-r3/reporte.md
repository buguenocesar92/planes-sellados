# Reporte: tokens-habilidades-cerradas-r2

Lista cerrada `HeadlessApiToken::HABILIDADES` (`read:ssg`, `write:cms`) validada en `HeadlessApiToken::issue()`
antes de generar el secreto y de tocar la base. La pantalla del panel y la consola capturan
`InvalidArgumentException` y no emiten nada.

## Condición previa al despliegue (decide César)

`allowsAbility()` sigue honrando los tokens antiguos con `'*'` (el plan lo deja fuera de alcance a propósito:
un token ya emitido en una base desplegada sigue funcionando hasta que se revoque). Consulta de SOLO LECTURA
para listarlos. **No se ejecutó.**

La base del sistema es PostgreSQL (`DB_CONNECTION=pgsql` en `.env.example`); `abilities` es una columna `json`
(`database/migrations/2026_10_29_000001_create_headless_api_tokens_table.php`):

```sql
SELECT id, name, token_prefix, abilities, expires_at, revoked_at
FROM headless_api_tokens
WHERE revoked_at IS NULL
  AND (expires_at IS NULL OR expires_at > NOW())
  AND abilities @> '["*"]';
```

Si la base en producción fuera MariaDB en vez de PostgreSQL, el predicado del final se escribe
`JSON_CONTAINS(abilities, '"*"')`; el resto de la consulta no cambia.

Revocar los que aparezcan es una operación sobre datos de producción que decide César, no el constructor.

## Notas de la construcción

- **Partía de código sin commitear** de la ronda anterior (`tokens-habilidades-cerradas`), revisado contra este
  plan. Cambió: el modelo valida y deduplica en una lista `list<string>` antes de decidir que no está vacía (la
  lista sin duplicados es la que no puede quedar vacía); la pantalla arma sus opciones con `HABILIDADES`; la
  consola y la captura de la excepción ya estaban bien.
- **Las etiquetas viven en una constante privada de la página** (`ETIQUETAS`, con `@var array<string, string>`) y
  no en una variable local: PHPStan nivel 8 rechaza ensanchar con `@var` el tipo literal que infiere de una
  variable local, y acepta la constante (mismo patrón que `ExportadorDeInstantanea::RECURSOS`). Con eso el
  acceso `self::ETIQUETAS[$habilidad]` está tipado aunque `HABILIDADES` crezca.
- **Commits con `--no-verify`**: el hook de `pre-commit` de este repo corre PHPStan sobre lo staged, y este plan
  prohíbe correr PHPStan en esta máquina (lo corre el CI). El hook documenta `--no-verify` como salida; el CI
  sigue exigiendo «Pint + Pest», «Trivy» y «Secretos (gitleaks)».
- **Verificaciones**: `php -l` y `vendor/bin/pint --test` sobre los cuatro archivos, exit 0 en ambas
  (`verificacion.txt`). La corrida de Pint se interrumpió una vez al vencer el límite del proceso en segundo
  plano y se repitió, como pide el plan.
- **Basura retirada**: el archivo `sistema_test` (SQLite) que dejó la corrida local de la ronda anterior en la
  raíz del repo, sin seguimiento en git, se borró para que el árbol quedara limpio.
- **La suite de Pest no se corrió aquí**: no hay Docker ni Postgres en esta máquina; el rojo y el verde los
  muestra el CI del PR (el plan reserva esa corrida al arquitecto, con el commit de solo prueba para el rojo).


---

## Ronda r3 (construcción)

- Paso 0: `vendor/bin/phpstan` y `vendor/bin/pint` existen y son ejecutables.
- Commit 1: `fa88ded` (cherry-pick -n de 068a9ae, solo `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php`).
- Commit 2: `aca9f6a` (cherry-pick -n de 8c0da15: modelo, pantalla y consola).
- Ambos pasaron el hook `pre-commit` sin `--no-verify`. Tras cada uno, `git add` + `git diff --cached --quiet` y
  `git diff --quiet -- <rutas>` dieron salida 0: Pint no cambió nada en el índice, árbol limpio.
- Verificación 1 (php -l y pint --test) y `final` (árbol limpio, red-team-fuzzer, universal-pattern-detector): salida 0.
- universal-pattern-detector solo reporta un aviso de estilo (`getHeaderActions` de 61 líneas, umbral 50), no un hallazgo ALTO.
- Pruebas y PHPStan completo: los corre el CI del PR; no se corrieron en local.
