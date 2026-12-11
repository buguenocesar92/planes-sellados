# Anexo — verificación final de `composer audit` (10-dic-2026)

Este archivo es un anexo del carril `calidad-seguridad-r2`. El estado sellado
(`~/.local/state/minimax-arquitecto/**`) no se toca; lo que sigue va ahí para quien revise.

## Qué pasó

La revisión 1 (compuertas mecánicas) dejó un solo motivo: la verificación final
`~/bin/carga-segura csr2-audit -- composer audit --locked --no-interaction` quedó *interrumpida*
(un `inicio` sin su `fin`): el bloque se cortó y nunca se completó.

Al volver a correrla (10-dic) el comando **sale en 1**: no es un corte, es rojo de verdad. Lo que
encontró son avisos publicados después de que el plan se sellara (2-dic):

- `laravel/framework` 13.45.0: tres avisos del **9-dic** (cabecera `X-Forwarded-Prefix` sin validar
  que se cuela en las URL generadas y en el correo de restablecimiento; atributos del tag de Vite sin
  escapar; bypass de redirección abierta en `RedirectResponse::enforceSameOrigin()`), todos
  `<13.46.0`.
- `laravel/mcp` 0.9.4 (sólo desarrollo, vía `laravel/boost`): tres avisos (SSRF por redirecciones del
  servidor MCP remoto, SSRF en el descubrimiento OAuth, redirect inseguro en OAuth).

## Qué se cambió

| Paquete | Antes | Después | Por qué |
|---|---|---|---|
| `laravel/framework` | 13.45.0 | 13.46.0 | tapa los tres avisos del 9-dic. El requisito pasa a `^13.46`, igual que en `develop`, para que no vuelva a bajar |
| `laravel/mcp` | 0.9.4 | 0.9.7 | tapa dos de los tres avisos; es la última versión dentro del rango que admite `laravel/boost` 2.x |

`composer update laravel/framework laravel/mcp --with-dependencies --no-scripts` (Composer 2.11.4) y
después `composer update --lock` para el hash de contenido. No cambió ningún archivo de `app/` ni de
`tests/`.

## El aviso que queda, y por qué se acepta

`PKSA-dy2g-9q4m-kp74` (medio): el cliente MCP sigue las redirecciones del servidor MCP remoto y con eso
habilita SSRF. Se corrige en `laravel/mcp` >=1.2.1.

**No hay versión parcheada dentro del rango:** `laravel/boost` 2.x exige
`laravel/mcp ^0.7.1|^0.8.0|^0.9.0` (2.7.0) o `^0.7.1|^0.8.0|^0.9.0|^1.0` (hasta el 2.11.1, el último
publicado): con `^1.0` el techo es 1.0.2, que sigue con dos avisos. Sacar el aviso exigiría quitar
`laravel/boost` —que es la herramienta de IA del repo (`boost:install`, `boost:mcp`, las skills)—, y eso
es decisión de César, no de este carril.

Por eso el aviso queda **ignorado a propósito y con el motivo escrito** en
`config.policy.advisories.ignore-id` (no en `audit.ignore`, que es otra cosa: el filtro de paquetes).
Con `on-block: false` el aviso sigue bloqueando la versión si alguien vuelve a activar
`policy.advisories.block`, así que no se pierde el aviso en el momento de instalar.

Alcance real: `laravel/mcp` es dependencia de desarrollo (lo trae `laravel/boost`), y la CI audita sólo
las dependencias de ejecución (`composer audit --no-dev --format=plain`, `.github/workflows/ci.yml:105`),
que con este cambio quedan limpias.

**Cuándo se revisa:** en cuanto `laravel/boost` admita `^1.2`, se sube `laravel/mcp` y se borra la
entrada de `ignore-id`.

## Verificaciones

Las del plan, con `verificar.sh`, en `tarea=final` (salida real en `verificacion.txt`):
aceptación (diff de las 4 pruebas contra `tests/Feature/`), Pint, `composer audit --locked`,
`red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .` y el estado limpio de `app/` y
`tests/`. La CI del PR se lee con el script de evidencia (`gh pr checks` sobre jobs terminados: no
arranca ninguno).
