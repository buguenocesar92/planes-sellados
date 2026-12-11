# Bloqueo: Tarea 5, paso 7 (comprobar-security.py sale con 1)

`python3 -I .superpowers/minimax/import-e2e-modulo/comprobar-security.py` sale con 1 y atribuye a la rama
los hallazgos preexistentes:

- semgrep `tainted-filename` en `app/Support/Despliegue/SecretosDeArchivo.php:41` (x2) y `:45`: «archivo de la rama»
- `composer-audit: la rama cambió composer.lock`

El plan pide detenerse en este caso y reportar `git log --oneline main..HEAD -- composer.lock`:

```
b5af93e fix(candados): sube hefesto/laravel-candados a v0.1.1 para aceptar la etapa builder
9cc4abc fix(composer): los paquetes hefesto/* se descargan por dist y no por git
70810eb fix(deps): sube laravel/framework a v13.42.0 por el aviso PKSA-yxbx-3c9s-cjt9
0169748 fix(deps): sube symfony a 8.1.11 para cerrar avisos de composer audit (#66)
c13d084 fix(dependencias): conservar formato del lock
f020b17 fix(dependencias): actualizar parches de Symfony
54f5d94 fix(security): actualiza dependencias vulnerables de Filament
4134a0e chore(security,cli): patch symfony/follow-redirects CVEs and add --json to all scaffold commands
f3fca6c fix(deps): sube livewire/livewire a 4.4.8 (PKSA-xhv3-nr94-h8db)
908c1c2 Subir Filament a 5.10.1 por los avisos de seguridad del 2026-10-08
```

`git log --oneline main..HEAD -- app/Support/Despliegue/SecretosDeArchivo.php` → `4259154 feat: cargar secretos de Compose antes del arranque`.

## Causa

La rama `main` **local** está desactualizada: apunta a `39a60ca` (2026-10-05) y está 564 commits por
detrás de HEAD. `origin/main` (`9c09045`, 2026-11-23) está solo 57 por detrás, y
`git log --oneline origin/main..HEAD -- composer.lock app/Support/Despliegue/SecretosDeArchivo.php`
sale **vacío**: ningún commit de este carril toca esos archivos. El script elige `main` cuando existe
(`existe_main`), así que compara contra una base vieja (846 archivos «de la rama»).

## Qué no hice y por qué

- No moví la rama `main` local (`git branch -f main origin/main` o `git fetch`): es una referencia compartida con
  otras sesiones y el plan no lo autoriza.
- No edité `comprobar-security.py`: el plan fija su contenido exacto.

## Para destrabar (decide el arquitecto)

Una de las dos:
1. Actualizar el `main` local a `origin/main` y repetir la misma cadena de `verificar.sh`.
2. Cambiar en el plan la base del comprobador a `origin/main` (o `git merge-base origin/main HEAD`).

El bloque rojo de `python3 -I …/comprobar-security.py` queda en `verificacion.txt` con exit 1.
`pendientes-security.md` sí quedó escrito, con regla y ruta de cada hallazgo. `sbom.cdx.json` quedó movido
fuera de la raíz.
