# Plan: las citas de la Ley 21.719 en SignuDoc nombran también la 19.628 (signudoc-citas-ley)

## Datos de cliente: no

Sin datos de clientes ni de personas.

Repo `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-signudoc` · rama `feature/signudoc-cliente` (PR abierto). Integración: va en la segunda
integración del 4-dic a `develop`. Este `plan.md` no se versiona.

Comando de test del carril (literal salvo `<ARCHIVO>`; se le llama `<PEST ARCHIVO>`):

```
~/bin/carga-segura portal-signudoc-citas-ley-pest -- ~/.local/state/portal-pest/pest.sh /home/cesar/ai-worktrees/hefesto-portal-signudoc sistema_def_signudoc_citas_ley_test <ARCHIVO>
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

Al integrar develop, `tests/Unit/Legal/CitasDeLeyEnComentariosTest.php` (regla: toda línea de `app`, `config`,
`routes`, `database` o `bootstrap` que cite la 21.719 cita también la 19.628 en la misma línea) falla en el CI de #37:
- `app/Firma/Firmante.php:12`: `* El portal no guarda estos datos (viven en SignuDoc; Ley 21.719,`
- `app/Models/SolicitudDeFirma.php:15`: `* Sin datos de los firmantes (viven en SignuDoc; Ley 21.719). Acotado al`
- `database/migrations/2026_11_27_120000_create_solicitudes_de_firma_table.php:13`: `* (Ley 21.719, minimización). …`

Base vigente: Ley 19.628; la 21.719 entra en vigencia el 15 de octubre de 2027. Nunca escribir que la 21.719 «rige».

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo puntual de una línea.

## Tarea 1: cada una de esas tres líneas cita también la 19.628

Archivos: los tres de arriba. Solo cambian esos comentarios: en la misma línea que nombra la 21.719 va la 19.628,
por ejemplo «Ley 19.628 y, desde el 15-10-2027, Ley 21.719». El sentido (minimización, los datos viven en SignuDoc)
no cambia. Se puede reflujar el párrafo del comentario si la línea queda larga. Ningún código cambia.

Test de aceptación: el existente `tests/Unit/Legal/CitasDeLeyEnComentariosTest.php`, sin cambios.

Verificación:
- Rojo: `bash $S/verificar.sh signudoc-citas-ley 1 --rojo '<PEST tests/Unit/Legal/CitasDeLeyEnComentariosTest.php>'`.
- Verde: `bash $S/verificar.sh signudoc-citas-ley 1 '<PEST tests/Unit/Legal/CitasDeLeyEnComentariosTest.php>'` → 0.
- Commit con `--only --` los tres archivos.

## Verificación final

- `bash $S/verificar.sh signudoc-citas-ley final './vendor/bin/pint --format agent app/Firma/Firmante.php app/Models/SolicitudDeFirma.php database/migrations/2026_11_27_120000_create_solicitudes_de_firma_table.php'` → 0 y `git status --porcelain` limpio.
- El arquitecto registra el CI del PR con `ci-github.sh`.

## Fuera de alcance

Cualquier cambio de código o de textos públicos.

PLAN_LISTO
