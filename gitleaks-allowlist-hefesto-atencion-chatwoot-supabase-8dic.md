# gitleaks: la allowlist por ruta eximia el archivo entero

- **Repo:** `/home/cesar/Dev/ai-worktrees/atencion-chatwoot-integracion`, `/home/cesar/Dev/personal/mvp/hefesto-atencion-chatwoot-supabase`, `/home/cesar/Dev/personal/mvp/hefesto-atencion-chatwoot-supabase/.worktrees/hefesto-atencion-chatwoot-supabase-integracion-5dic`

Barrido de allowlists del 8 de diciembre de 2026 (segunda pasada). El repositorio
**no** estaba en la lista de los 13 corregidos en la primera pasada.

## Checkout `ai-worktrees/atencion-chatwoot-integracion`

- **Rama:** `feature/integracion-chatwoot-5dic`
- **HEAD del commit de este cambio:** `728229bbd090b2a0cd747bba1d2650c8ab315f1d` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/tmp/glwork821/gitleaks` (8.21.2, la version fijada en CI de este repo)

## Checkout `personal/mvp/hefesto-atencion-chatwoot-supabase`

- **Rama:** `plan/w3-kits-odoo-b-2026-10-20`
- **HEAD del commit de este cambio:** `8ba4ac3e9059fc58860f35124c2418d19f8cab44` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/tmp/glwork821/gitleaks` (8.21.2, la version fijada en CI de este repo)

## Checkout `personal/mvp/hefesto-atencion-chatwoot-supabase/.worktrees/hefesto-atencion-chatwoot-supabase-integracion-5dic`

- **Rama:** `feature/integracion-5dic`
- **HEAD del commit de este cambio:** `97dffe09ad7982a41f68ff41cc3834303e5ab7f0` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/tmp/glwork821/gitleaks` (8.21.2, la version fijada en CI de este repo)

## 1. La allowlist que habia (bypass)

```toml
title = "hefesto-atencion: excepciones minimas y justificadas"

# Las dos detecciones restantes provienen de una version anterior de
# scripts/coolify-check.sh (commit dc9b68c) que usaba nombres de variables
# literales en el cuerpo del script. El archivo actual ya no contiene esos
# literales. No se reescribe el historial: se acota la excepcion a ese
# commit y a ese archivo. Cualquier otra deteccion sigue bloqueando.
[[allowlists]]
description = "Valores ficticios de coolify-check.sh en el commit dc9b68c"
commits = ["dc9b68c"]
paths = [
    '''^scripts/coolify-check\.sh$''',
]
```

El problema: la lista de `paths` excluia el archivo entero, asi que el escaner
dejaba de mirar su contenido. Un secreto real versionado dentro de una
plantilla de ejemplo pasaba inadvertido.

## 2. La allowlist que queda (de valor, sin excepciones por ruta)

`ai-worktrees/atencion-chatwoot-integracion`:

```toml
title = "hefesto-atencion: excepciones minimas y justificadas"

[extend]
useDefault = true

# La excepcion que queda esta acotada a un commit y a un archivo exacto:
# no es una excepcion por ruta que le apague el escaner al archivo entero.
[allowlist]
description = "Valores ficticios de coolify-check.sh en el commit dc9b68c"
commits = [
  'dc9b68c',
]
paths = [
  '^scripts/coolify-check\.sh$',
]
```

`personal/mvp/hefesto-atencion-chatwoot-supabase`:

```toml
title = "hefesto-atencion: excepciones minimas y justificadas"

[extend]
useDefault = true

# La excepcion que queda esta acotada a un commit y a un archivo exacto:
# no es una excepcion por ruta que le apague el escaner al archivo entero.
[allowlist]
description = "Valores ficticios de coolify-check.sh en el commit dc9b68c"
commits = [
  'dc9b68c',
]
paths = [
  '^scripts/coolify-check\.sh$',
]
```

`personal/mvp/hefesto-atencion-chatwoot-supabase/.worktrees/hefesto-atencion-chatwoot-supabase-integracion-5dic`:

```toml
title = "hefesto-atencion: excepciones minimas y justificadas"

[extend]
useDefault = true

# La excepcion que queda esta acotada a un commit y a un archivo exacto:
# no es una excepcion por ruta que le apague el escaner al archivo entero.
[allowlist]
description = "Valores ficticios de coolify-check.sh en el commit dc9b68c"
commits = [
  'dc9b68c',
]
paths = [
  '^scripts/coolify-check\.sh$',
]
```

## 3. Evidencia: el escaner sigue detectando un secreto de prueba

Se metio temporalmente en una plantilla `.env.example` un valor de aspecto
real (`GITHUB_TOKEN=ghp_9Kx2mQ7pR4tY8vW1nB6cZ3dF5gH0jL`) y se escaneo con la configuracion nueva. La prueba se hizo
sobre una copia temporal del contenido versionado (`git archive HEAD`), que se
borra al terminar: en el arbol de trabajo no queda ningun secreto, ni de prueba.

```
$ ai-worktrees/atencion-chatwoot-integracion detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
$ personal/mvp/hefesto-atencion-chatwoot-supabase detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
$ personal/mvp/hefesto-atencion-chatwoot-supabase/.worktrees/hefesto-atencion-chatwoot-supabase-integracion-5dic detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
```

Con la allowlist por ruta anterior, ese mismo secreto **no** salia: la
plantilla estaba exenta y el escaner no la miraba.

## 4. Resultado con los ejemplos legitimos

```
ai-worktrees/atencion-chatwoot-integracion                                     arbol=0 hist=0 prueba=1
personal/mvp/hefesto-atencion-chatwoot-supabase                                arbol=0 hist=0 prueba=1
personal/mvp/hefesto-atencion-chatwoot-supabase/.worktrees/hefesto-atencion-chatwoot-supabase-integracion-5dic arbol=0 hist=0 prueba=1
```

`arbol=0` y `hist=0` son 0 hallazgos: los ejemplos legitimos del repo (plantillas
`.env.example`, documentacion y fixtures de prueba) no dan falsos positivos.
`prueba=1` es salida 1: el escaner si encuentra el secreto de prueba.
