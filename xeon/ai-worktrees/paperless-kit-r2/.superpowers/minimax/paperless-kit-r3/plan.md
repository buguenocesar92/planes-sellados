# Plan paperless-kit-r3 — el ensayo crea la etiqueta sintética con campos que existen en paperless-ngx 3.3.1

Entidad: **Hefesto** (`Hefesto-spa/hefesto-archivo-paperless-supabase`). Worktree `/home/cesar/ai-worktrees/paperless-kit-r2`,
rama `feature/integracion-kit-r2`. Parte del estado ya commiteado de `paperless-kit-r2`: Tareas 1-5 en verde
(`aee2b4a..30cdf4f`, evidencia en `.superpowers/minimax/paperless-kit-r2/verificacion.txt`). La base de revisión de este
slug es `0625372` (develop), para que `revisar` vea el kit entero, que nunca se revisó.
Constructor: Claude Sonnet headless. Crítica: Opus. Revisor: Claude Opus (`ARQUITECTO_CADENA=claude`). Excepción a la
cadena global `copilot,…`: el brief de César del 2026-12-10 para este lote fija crítica y revisión solo con Opus (igual que
`paperless-kit-r2`, plan:6-8). Zona sensible (respaldos): la PR queda abierta sin merge.

## Datos de cliente: no

Solo datos sintéticos (una etiqueta, un tipo de documento y un archivo de prueba en el ensayo).

## Diagnóstico (medido el 2026-12-10)

- La Tarea 6 de `paperless-kit-r2` (ensayo real) falló al inyectar los datos sintéticos
  (`.superpowers/minimax/paperless-kit-r2/bloqueo.md`, bloque registrado en su `verificacion.txt`):
  `django.core.exceptions.FieldError: Cannot resolve keyword 'slug' into field. Choices are: color, documents, id,
  is_inbox_tag, is_insensitive, mailrule, match, matching_algorithm, name, owner, owner_id, tn_ancestors_count, …`.
- Causa: `scripts/ensayo_restauracion.sh:227` es `Tag.objects.get_or_create(name='$ETIQUETA', slug='etiqueta-ensayo')`.
- Verificado en el código de la versión que usa el kit (`deploy/compose.yaml:33`,
  `paperlessngx/paperless-ngx:3.3.1@sha256:cb91bf…`): `src/documents/models.py` en la etiqueta `v3.3.1`
  (commit `c77cfb71543d8e670938ca565ddc8de17b0b8406`, leído con `gh api` por el arquitecto):
  - `:47-76` `class MatchingModel(ModelWithOwner)`: campos `name`, `match`, `matching_algorithm`, `is_insensitive`
    (más `owner` de `ModelWithOwner`).
  - `:103-115` `class Tag(MatchingModel, TreeNodeModel)`: agrega solo `color` e `is_inbox_tag`. **No hay `slug`.**
  - `:142` `class DocumentType(MatchingModel)`: sin campos propios.
  - Los únicos `slug` del archivo (`:1083`, `:1145`) son de `ShareLink` (`:1063`) y `ShareLinkBundle` (`:1123`).
- `:228` `DocumentType.objects.get_or_create(name='$TIPO')` usa solo `name`: correcto.
- La comprobación posterior (`scripts/ensayo_restauracion.sh:298-300`) busca la etiqueta por `name` en `documents_tag`;
  no depende del slug. Con quitar `slug=…` basta.
- Hoy ningún test ejecuta el bloque Python del ensayo: el error solo aparece con Docker, tras levantar una instancia
  (varios minutos). La Tarea 1 lo cubre con un test bats sin Docker: extrae el bloque del script (líneas entre
  `manage.py shell -c "` y `" >/dev/null`, `:225-230`) y lo ejecuta contra un doble de `documents.models` que acepta
  solo los campos medidos arriba. La CI ya corre `bats tests/` con `python3` (`.github/workflows/ci.yml:21-23,97-104`).
- Ensayo del arquitecto (10-dic, copia en el scratchpad, sin Docker): con el stub y el bats literales de la Tarea 1,
  `bats tests/ensayo_datos.bats` da `ok 1`, `not ok 2`, `ok 3` (exit 1) sobre el script actual, y 3/3 (exit 0) tras el
  cambio del paso 5; `py_compile` del stub y `shellcheck -S warning -x` del script, limpios.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**: es quitar un argumento y agregar un test con un doble (stub) del módulo.

## Docker permitido

Solo en la Tarea 2 (el ensayo) y con este alcance EXACTO (el mismo de `paperless-kit-r2`, Tarea 6):
- Imágenes fijadas por digest, las del compose del kit:
  `postgres:17-alpine@sha256:b0f9560a2de083e2cc7382e75f808c7381a32852a7ec49117deedb300e552b24`,
  `valkey/valkey:9-alpine@sha256:48332870af354a799964c0012ae1194a0bf2bf894eb508f945810596dc2d8d11`,
  `paperlessngx/paperless-ngx:3.3.1@sha256:cb91bfb468e63025a9d10c01b54c33665113668eee61b490db96de19b860b9c4`.
- Solo lo que hace `scripts/ensayo_restauracion.sh`: redes efímeras con subred explícita entre `10.253.61.0/24` y
  `10.253.150.0/24`, la que elija `elegir_subnet` (`scripts/ensayo_restauracion.sh:73-84`), volúmenes y contenedores propios del ensayo, que el script borra al terminar; `docker inspect`/`ps`
  solo sobre esos.
- Lectura de nombres y subredes de todos los recursos del host (`scripts/ensayo_sin_restos.sh`), sin modificarlos.
- Rescate de la Tarea 2: `docker rm -f -v`, `docker volume rm` y `docker network rm` solo sobre recursos con prefijo
  `hefesto-archivo-ensayo-`, en las condiciones del rescate.
- Tarea final: `docker compose … config` (directo y dentro de `scripts/coolify-check.sh`): solo renderiza el YAML.
- Nunca: publicar puertos en el host, `privileged`, montar `docker.sock`, tocar contenedores, redes o volúmenes ajenos,
  Coolify, un Supabase real ni datos reales.

## Reglas para el constructor

- `<wt>=/home/cesar/ai-worktrees/paperless-kit-r2`. Cada verificación, desde la raíz del worktree
  (`env -C /home/cesar/ai-worktrees/paperless-kit-r2 …`), llamando a `verificar.sh` por su ruta absoluta
  `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh` (cada llamada a Bash es un proceso
  nuevo: una variable `S` definida en otra llamada no sobrevive).
- TDD: primero el `--rojo`, después el cambio, después los verdes. Nunca registrar sin `--rojo` un comando que se sepa rojo.
- Commits en español, sin atribución a IA, con el mensaje y las rutas literales del plan.
- Prohibidos: `--no-verify`, `*_OMITIR`, `SKIP_PREPUSH*`, `CARGA_MAX*`, `git stash`, `git reset --hard`, push, `gh`,
  leer `.env`/`deploy/.env`, `~/.config`, tokens ajenos; editar `plan.md`, `verificacion.txt` o archivos de
  `.superpowers/minimax/paperless-kit-r2/`. Docker solo con el alcance de `## Docker permitido`.
- Si un test de aceptación resulta contradictorio, o el ensayo falla por otra causa, **parar y escribir**
  `.superpowers/minimax/paperless-kit-r3/bloqueo.md` con la salida; no se cambia un test para que pase ni se corrige el
  script fuera de este plan.

## Tarea 1 — Test sin Docker de los datos sintéticos y quitar `slug` de la etiqueta

**Archivos**: `tests/stubs/paperless/documents/__init__.py` (nuevo, vacío), `tests/stubs/paperless/documents/models.py`
(nuevo), `tests/ensayo_datos.bats` (nuevo), `scripts/ensayo_restauracion.sh` (una línea).

1. Crear `tests/stubs/paperless/documents/__init__.py` vacío (0 bytes).
2. Crear `tests/stubs/paperless/documents/models.py`, LITERAL:

```python
"""Doble de documents.models de paperless-ngx 3.3.1 para probar el ensayo sin Docker.

Solo los campos, medidos en src/documents/models.py de la etiqueta v3.3.1:
MatchingModel (name, match, matching_algorithm, is_insensitive) + ModelWithOwner (owner);
Tag agrega color e is_inbox_tag; DocumentType no agrega nada. Tag no tiene slug.
"""


class FieldError(Exception):
    pass


class _Manager:
    def __init__(self, campos):
        self.campos = frozenset(campos)

    def get_or_create(self, defaults=None, **kwargs):
        desconocidos = sorted((set(kwargs) | set(defaults or {})) - self.campos)
        if desconocidos:
            raise FieldError(f"Cannot resolve keyword {desconocidos[0]!r} into field")
        return object(), True


_MATCHING = ("id", "name", "match", "matching_algorithm", "is_insensitive", "owner")


class Tag:
    objects = _Manager((*_MATCHING, "color", "is_inbox_tag"))


class DocumentType:
    objects = _Manager(_MATCHING)
```

3. Crear `tests/ensayo_datos.bats`, LITERAL:

```bash
#!/usr/bin/env bats
# El bloque Python que inyecta los datos sinteticos del ensayo solo usa campos
# que existen en paperless-ngx 3.3.1 (sin Docker: contra un doble del modelo).

setup() {
  RAIZ="$(realpath "$BATS_TEST_DIRNAME/..")"
  STUB="$RAIZ/tests/stubs/paperless"
}

bloque_python() {
  awk '/manage\.py shell -c "$/{dentro=1; next} dentro && /^" >\/dev\/null/{exit} dentro {print}' \
    "$RAIZ/scripts/ensayo_restauracion.sh" \
    | sed -e 's/[$]ETIQUETA/ETIQUETA-ENSAYO/g' -e 's/[$]TIPO/TIPO-ENSAYO/g'
}

@test "el ensayo tiene el bloque de datos sinteticos con etiqueta y tipo" {
  run bloque_python
  [ "$status" -eq 0 ]
  [[ "$output" == *"Tag.objects.get_or_create("* ]]
  [[ "$output" == *"DocumentType.objects.get_or_create("* ]]
  [[ "$output" == *"print('datos sinteticos creados')"* ]]
}

@test "los datos sinteticos usan solo campos de paperless-ngx 3.3.1" {
  bloque="$(bloque_python)"
  [ -n "$bloque" ]
  run env PYTHONPATH="$STUB" python3 -c "$bloque"
  [ "$status" -eq 0 ]
  [[ "$output" == *"datos sinteticos creados"* ]]
}

@test "el doble del modelo rechaza slug en Tag, como la 3.3.1" {
  run env PYTHONPATH="$STUB" python3 -c \
    "from documents.models import Tag; Tag.objects.get_or_create(name='x', slug='x')"
  [ "$status" -ne 0 ]
  [[ "$output" == *"Cannot resolve keyword 'slug'"* ]]
}
```

4. Rojo (abajo): el segundo test falla hoy (`FieldError` por `slug`); el primero y el tercero pasan.
5. Cambio mínimo: en `scripts/ensayo_restauracion.sh:227`, la línea
   `Tag.objects.get_or_create(name='$ETIQUETA', slug='etiqueta-ensayo')` pasa a ser EXACTAMENTE
   `Tag.objects.get_or_create(name='$ETIQUETA')`. Nada más cambia en el script.

**Tests de aceptación**: `tests/ensayo_datos.bats` 3/3 en verde; el resto de la suite sigue en verde; el script sigue
pasando `bash -n`, `shellcheck` y el `comprobar_ensayo.sh` de r2.

**Verificación** (desde la raíz del worktree)
```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 1 --rojo 'bats tests/ensayo_datos.bats'
# (cambio del paso 5)
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 1 'bats tests/ensayo_datos.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 1 'bats tests/'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 1 'bash -n scripts/ensayo_restauracion.sh && shellcheck -S warning -x scripts/ensayo_restauracion.sh && bash .superpowers/minimax/paperless-kit-r2/comprobar_ensayo.sh'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 1 'bash -c "! grep -n slug scripts/ensayo_restauracion.sh"'
```

**Commit**:
```bash
git -C /home/cesar/ai-worktrees/paperless-kit-r2 add -- tests/stubs/paperless/documents/__init__.py tests/stubs/paperless/documents/models.py tests/ensayo_datos.bats scripts/ensayo_restauracion.sh
git -C /home/cesar/ai-worktrees/paperless-kit-r2 -c core.fsmonitor=false commit --only -m "El ensayo crea la etiqueta sintetica sin slug, que Tag no tiene en paperless-ngx 3.3.1, y un test sin Docker lo cubre" -- tests/stubs/paperless/documents/__init__.py tests/stubs/paperless/documents/models.py tests/ensayo_datos.bats scripts/ensayo_restauracion.sh
```
Después, `git -C /home/cesar/ai-worktrees/paperless-kit-r2 show --stat --format= HEAD` lista exactamente esas cuatro rutas.

## Tarea 2 — Ensayo real del ciclo de respaldo y restauración (Docker permitido)

**Pasos**
0. Antes del ensayo, comprobar que no quedan restos de otra corrida (primera y segunda línea de la Verificación: ni
   recursos Docker del ensayo, ni el directorio por omisión, ni `$HOME/.cache/hefesto-archivo-ensayos-r2`, que el script
   borraría sin avisar). Si alguna sale ≠ 0: `bloqueo.md` con la lista y PARAR **sin borrar nada**.
1. Correr el ensayo con el directorio propio `$HOME/.cache/hefesto-archivo-ensayos-r2`. Sin cambios de código: si
   falla, `bloqueo.md` con la salida y PARAR. Ejecutar la tercera línea de la Verificación con la herramienta Bash y
   `timeout: 3600000` (el arquitecto lanza al constructor con `BASH_DEFAULT_TIMEOUT_MS=3600000` y
   `BASH_MAX_TIMEOUT_MS=3600000`). Si el entorno no admite ese límite, lanzarla con `run_in_background: true` y esperar
   a que termine leyendo su salida antes de la línea siguiente. No ejecutar la cuarta línea hasta que la tercera haya
   terminado. Un corte por tiempo NO cuenta como fallo del ensayo: anotarlo en `bloqueo.md` como «corte por tiempo» y
   aplicar el rescate de abajo.
2. Comprobar después que no quedó nada del ensayo.

**Tests de aceptación**: el ensayo levanta origen y destino, inyecta los datos sintéticos, respalda, `check_backup`
pasa, un destino con datos ajenos se rechaza, la restauración sobre el destino con línea base termina, el servicio
restaurado responde y el contenido sintético vuelve. Sale 0 y limpia.

**Verificación**
```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 2 'echo previo; bash scripts/ensayo_sin_restos.sh'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 2 'echo antes; test ! -e "$HOME/.cache/hefesto-archivo-ensayos" && test ! -e "$HOME/.cache/hefesto-archivo-ensayos-r2"'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 2 'bash scripts/ensayo_restauracion.sh "$HOME/.cache/hefesto-archivo-ensayos-r2"'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 2 'echo despues; test ! -e "$HOME/.cache/hefesto-archivo-ensayos" && test ! -e "$HOME/.cache/hefesto-archivo-ensayos-r2"'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 2 'bash scripts/ensayo_sin_restos.sh'
```

Si el bloque de `verificar.sh` queda sin `fin` (sesión cortada) y SOLO si el chequeo previo salió 0: (a) comprobar con
`pgrep -f scripts/ensayo_restauracion.sh` que el ensayo ya no corre; si corre, esperar a que termine. (b) Correr
`bash scripts/ensayo_sin_restos.sh` y registrar su salida en `bloqueo.md`. (c) Borrar, por nombre exacto, solo los
recursos listados cuyo nombre empiece por `hefesto-archivo-ensayo-`, con `docker rm -f -v`, `docker volume rm` o
`docker network rm`. Cualquier otro nombre listado se anota en `bloqueo.md` y NO se toca. (d) PARAR.

**Commit**: ninguno.

## Tarea final

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 final 'bats tests/'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 final 'docker compose --env-file deploy/.env.example -f deploy/compose.yaml config --quiet && bash scripts/coolify-check.sh'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 final 'python3 -m py_compile scripts/*.py tests/stubs/paperless/documents/models.py && shellcheck -S warning -x scripts/*.sh deploy/ops/preflight.sh && for f in scripts/*.sh deploy/ops/preflight.sh; do bash -n "$f" || exit 1; done'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 final 'gitleaks detect --source . --no-banner --redact'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 final 'red-team-fuzzer --base 0625372 .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 final 'universal-pattern-detector --with-semgrep --base 0625372 .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 final 'bash -c "! git log 0625372..HEAD --format=%B%an%ae | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh paperless-kit-r3 final 'test -z "$(git status --porcelain --untracked-files=all -- scripts tests deploy docs catalogo.yaml README.md .github)"'
```
Después, el ARQUITECTO empuja la rama, abre la PR a `develop` y registra `ci-github.sh`.

## Crítica Opus ronda 1 (10-dic): 3 objeciones aplicadas

(1) los chequeos antes/después miran también `…-ensayos-r2`; (2) la cadena `claude` queda justificada arriba (brief de
César del 10-dic para este lote); (3) `git add` y `commit --only` con la misma lista de rutas.

## Crítica Opus ronda 2 (10-dic): 2 objeciones aplicadas

(1) el rango de subredes de «Docker permitido» es el que puede elegir `elegir_subnet` (61-150); (2) el doble del modelo
valida también las claves de `defaults`.

## Crítica Opus ronda 3 (10-dic): 1 objeción aplicada

(1) el ensayo dura más que el límite por omisión de Bash: tiempo explícito de 1 h y espera hasta el final.

## Crítica Opus ronda 4 (10-dic): 1 objeción aplicada

(1) rescate acotado: espera a que el ensayo termine (`pgrep`), borra solo `hefesto-archivo-ensayo-*` y Docker permitido
lo autoriza. Medido por el arquitecto: `git log 0625372..HEAD --format=%B%an%ae` no contiene ninguna de las palabras
del chequeo de autoría (grep sale 1).

## Fuera de alcance

- Todo lo de `paperless-kit-r2` ya construido (Tareas 1-5), salvo la línea `scripts/ensayo_restauracion.sh:227`.
- Coolify de producción, el VPS, un Supabase real, una CA real o documentos reales.
- Fijar por SHA las acciones de `ci.yml` y el checksum del gitleaks de la CI (pendiente, plan propio).
- Release a `main`, tags. Zona sensible (respaldos y restauración): la PR queda abierta sin merge.

PLAN_LISTO
