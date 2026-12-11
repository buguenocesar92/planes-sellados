# Vigilancia local del `/readyz` y de los respaldos de las islas (readyz-alertas)

- Repo: `infra-contabo` (Hefesto) · Rama: `feature/minimax-readyz-alertas` · Base: `c8bf427`
- Worktree: `/tmp/ai-worktrees/infra-contabo-readyz-alertas`
- Plan: `.superpowers/minimax/readyz-alertas/plan.md` · Evidencia: `verificacion.txt` (mismo directorio)

## Qué hace

`islas-salud` (timer `islas-salud.timer`, cada 5 min) vigila cada isla con `entrada: borde`:

1. **Sondea su `/readyz`** por HTTP en la IP de escucha de la red de las islas. Avisa `ISLA_READYZ` con
   `estado=caida` al tercer fallo seguido (o al umbral que se configure) y con `estado=recuperada` cuando la
   isla vuelve después de una caída ya avisada. Durante una caída seguida no repite el aviso.
2. **Mide la antigüedad de su último respaldo** desde una marca local que deja el backup exitoso
   (`/var/lib/respaldos/ultimo-exitoso/isla-<slug>`). Avisa `ISLA_RESPALDO` con `estado=atrasado`,
   `estado=sin_respaldo` o `estado=recuperada`.

En las dos alertas solo van el slug, el estado y la hora: ni el repositorio de restic, ni las horas, ni el
cuerpo de la respuesta.

**Apagada por omisión** (`islas_salud_activa: false`): con los defaults del rol no se instala ni se habilita
ningún timer. Para encenderla, en la aplicación (sin tocar `group_vars`):

```bash
make apply TAGS=islas EXTRA='-e islas_salud_activa=true -e islas_salud_fallos=3 -e islas_salud_respaldo_max_horas=26'
```

## Decisiones que importan

- **El host del sondeo no se configura**: es una constante del programa (`HOST_LOCAL`), la IP de escucha de la
  red de las islas. La configuración (`/etc/islas/islas-salud.conf`) solo trae `slug puerto respaldo`: ni hosts
  ni URLs, y una línea inválida hace salir el sondeo con código 2 antes de tocar la red.
- **Esa constante y `islas_ip_escucha` se comparan** en `roles/islas/tasks/validar.yml` cuando la vigilancia
  está encendida: si la red de las islas cambia, hay que cambiar las dos. Sin esta comprobación, el programa
  podía seguir sondeando una IP vieja y avisar de caídas que no existen (hallazgo de la auditoría del
  arquitecto, 2026-11-22).
- **La antigüedad del respaldo sale de una marca local**, no de `respaldo estado`: el sondeo no entra a R2, no
  carga credenciales, no usa restic ni su caché (enmienda del arquitecto, 2026-11-17). La marca la escribe
  `roles/respaldos/files/respaldo` al terminar cada backup correcto (escritura atómica, permisos 0600).
- **La unidad corre como root sin capacidades** (`CapabilityBoundingSet=` vacío, `NoNewPrivileges=yes`,
  `ProtectSystem=strict`, `RestrictAddressFamilies=AF_UNIX AF_INET`): solo escribe en su directorio de estado y
  en el log de alertas, y solo lee las marcas locales.
- **Sin patrón formal**: es una máquina de estados pequeña y local (decisión del arquitecto).

## Archivos

| Archivo | Qué |
|---|---|
| `roles/islas/files/islas-salud` | El programa de sondeo. |
| `roles/islas/templates/islas-salud.{conf,service,timer}.j2` | Configuración, unidad y timer. |
| `roles/islas/tasks/{main,validar}.yml` | Instalación/retiro y validaciones. |
| `roles/islas/defaults/main.yml` | Interruptor y umbrales (apagados por omisión). |
| `roles/alertas_envio/{defaults/main.yml,files/alerta-enviar}` | Los dos tipos nuevos salen al momento. |
| `roles/respaldos/files/respaldo` | Deja la marca local tras un backup exitoso. |
| `tests/islas-salud.bats`, `tests/islas.bats`, `tests/alertas-envio.bats`, `tests/respaldos.bats` | Contrato en bats. |
| `tests/comparar-suite.sh` | Compara la suite de la base con la de la rama. |
| `README.md` | Qué hace, cómo se enciende, qué alertas emite. |

## Verificaciones

Todo registrado con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh readyz-alertas <tarea|final> '<comando>'`
(salida y código de salida real en `verificacion.txt`).

| Tarea | Comando | Resultado |
|---|---|---|
| 4 (IP del sondeo) | `bats --filter "sondea" tests/islas.bats tests/islas-salud.bats` | rojo antes del assert, verde después |
| 3 | `bats tests/islas.bats tests/islas-salud.bats tests/alertas-envio.bats` | 0 |
| 3 | `make lint` (yamllint, ansible-lint, shellcheck, gitleaks) | 0 |
| 3 | `make shellcheck` | 0 |
| 3 | `bats tests/` (PATH con `/tmp/bin-sistema` primero) | 0 |
| final | `tests/comparar-suite.sh comparar <fallos-base> <fallos-rama>` | 0 (la rama no agrega fallos) |
| final | `red-team-fuzzer .` | 0 |
| final | `universal-pattern-detector --with-semgrep .` | 0 |

## Notas de entorno

- Los tests necesitan que el PATH anteponga un directorio con un symlink `python3 -> /usr/bin/python3`: con el
  intérprete del venv (sin `jinja2`) fallan pruebas ajenas a este cambio.
- `tests/islas-aislamiento-docker.bats` necesita la imagen `redis:7` por digest en el host; si no está, el
  archivo falla (no hay skip). Se bajó a mano para dejar la suite verde.
- No se hizo push, merge ni despliegue: el plan no lo pide.
