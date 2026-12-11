# Plan: la plantilla vuelve a rotular el ejemplo de API_PUBLICA_ORIGENES (subdominio-plantilla-origen)

## Datos de cliente: no

Sin datos de clientes ni de personas.

Repo `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-subdominio` · rama `feature/portal-subdominio` (PR abierto). Integración: va en la segunda
integración del 4-dic a `develop`. Este `plan.md` no se versiona.

Comando de test del carril (literal salvo `<ARCHIVO>`; se le llama `<PEST ARCHIVO>`):

```
~/bin/carga-segura portal-subdominio-plantilla-origen-pest -- ~/.local/state/portal-pest/pest.sh /home/cesar/ai-worktrees/hefesto-portal-subdominio sistema_def_subdominio_plantilla_origen_test <ARCHIVO>
```

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Reglas de trabajo para quien construye

- Un commit local por tarea, en español, con el porqué y **sin ninguna atribución a IA**, con
  `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`. Nada de push, PR ni merge. Nunca
  `core.hooksPath`, `--no-verify`, `SKIP_PREPUSH_TESTS`, `SKIP=` ni variables `*_OMITIR`.
- No leer `.env`. No tocar nada fuera de este worktree. No cambiar dependencias. No cambiar `CARGA_MAX_*`.
- No cambiar tests existentes ni debilitarlos: el test que hoy falla es el de aceptación.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, o algo del plan es imposible, escribe
  `bloqueo.md` en la carpeta del plan con el motivo y el error literal, y PARA.

## Docker permitido

Solo `docker exec` de `~/.local/state/portal-pest/pest.sh` a `hefesto-portal-app-mariadb`, para crear la base de test
del carril y leer su usuario de test. Nada más; nunca `docker` invocado directamente. La credencial nunca se imprime.

## Prohibiciones de entorno

- Prohibido `podman`, `nsenter`, mirar procesos ajenos, archivos de `~/.config`, claves de sops y variables
  `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET`. Prohibido editar a mano `verificacion.txt`.

## Régimen del 2-dic

En local solo tests de un archivo por `carga-segura` y Pint correctivo sobre lo tocado. Suite completa, PHPStan del
proyecto, Playwright y E2E: los cubre el CI del PR, que registra el arquitecto.

## Diagnóstico

`tests/Feature/Seguridad/PlantillaDelSubdominioDelPortalTest.php:56-64` exige que `.env.example` contenga la línea
`#   Ejemplo (no es un valor decidido): API_PUBLICA_ORIGENES=https://hefesto-studio.cl`. El commit 8660dc1 la agregó,
pero la fusión de develop 40eaa68 la perdió al resolver el conflicto con el bloque nuevo de develop
(`.env.example:383-394`, «El día que se abra, se podrá declarar el origen exacto, sin decidirlo en esta plantilla»).
Por eso falla el CI de #47. La línea activa `API_PUBLICA_ORIGENES=` sigue vacía, y así debe quedar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo puntual de una línea.

## Tarea 1: el ejemplo rotulado vuelve a la plantilla

Archivo: `.env.example`. Solo esto, y ninguna otra línea:
- `.env.example:390` se reemplaza entera por:
  `# se abra, se podrá declarar el origen exacto; el de abajo es solo un ejemplo:`
- Después del bloque `# Ojo: …` (`:391-393`) y justo antes de `API_PUBLICA_ORIGENES=`, se insertan estas dos líneas,
  siguiendo el patrón de `:409-410`:
  ```
  # Si el sitio raíz llega a consumirla (cambio del apex, decisión de César):
  #   Ejemplo (no es un valor decidido): API_PUBLICA_ORIGENES=https://hefesto-studio.cl
  ```

Test de aceptación: el existente `tests/Feature/Seguridad/PlantillaDelSubdominioDelPortalTest.php`, sin cambios.

Verificación:
- Rojo: `bash $S/verificar.sh subdominio-plantilla-origen 1 --rojo '<PEST tests/Feature/Seguridad/PlantillaDelSubdominioDelPortalTest.php>'`.
- Verde: `bash $S/verificar.sh subdominio-plantilla-origen 1 '<PEST tests/Feature/Seguridad/PlantillaDelSubdominioDelPortalTest.php>'` → 0.
- Posición: `bash $S/verificar.sh subdominio-plantilla-origen 1 'bash .superpowers/minimax/subdominio-plantilla-origen/chk.sh'` → 0
  (el ejemplo queda en la línea inmediatamente anterior a `API_PUBLICA_ORIGENES=` y el diff solo toca comentarios).
- Commit con `--only -- .env.example`.

## Verificación final

- `git status --porcelain` limpio. El arquitecto registra el CI del PR con `ci-github.sh`.

## Fuera de alcance

Las líneas activas, `config/cors.php` y cualquier valor de producción. Nada que apunte el apex a la isla del portal.

## Crítica del plan (4-dic)

Crítica de Opus como último recurso (Codex sin cuota hasta las 15:49, Copilot con 402, Gemini fuera): «CRITICA:
OBJECIONES», 3 objeciones, todas incorporadas: texto literal, comprobación de posición y comprobación de que el diff
solo toca comentarios (en `chk.sh`, escrito por el arquitecto). Se re-sella con `ARQ_CRITICA_PLAN=0`.

PLAN_LISTO
