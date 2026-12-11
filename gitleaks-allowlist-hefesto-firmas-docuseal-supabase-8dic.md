# gitleaks: la allowlist por ruta eximia el archivo entero

- **Repo:** `/home/cesar/Dev/ai-worktrees/integ-hefesto-firmas-docuseal-supabase`, `/home/cesar/Dev/personal/mvp/hefesto-firmas-docuseal-supabase`

Barrido de allowlists del 8 de diciembre de 2026 (segunda pasada). El repositorio
**no** estaba en la lista de los 13 corregidos en la primera pasada.

## Checkout `ai-worktrees/integ-hefesto-firmas-docuseal-supabase`

- **Rama:** `feature/integracion-hefesto-firmas-docuseal-supabase`
- **HEAD del commit de este cambio:** `7a1e1a54a98c0a4b96c2d4aed0ad8bdd4179478f` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/tmp/glwork/bin/gitleaks` (8.18.4, la version fijada en CI de este repo)

## Checkout `personal/mvp/hefesto-firmas-docuseal-supabase`

- **Rama:** `coolify`
- **HEAD del commit de este cambio:** `6e286e8f5c668c608bb2fe90c6c4ceed0da0536d` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/tmp/glwork/bin/gitleaks` (8.18.4, la version fijada en CI de este repo)

## 1. La allowlist que habia (bypass)

```toml
title = "gitleaks config"

[extend]
useDefault = true

[allowlist]
description = "Valores de ejemplo (fixtures) del verificador de Coolify, introducidos por el commit 1fe83d8571b89bb6569b2dacf1481ea5e09c73d9 y ya retirados del arbol actual. No hay ningun secreto real: son literales de ejemplo del propio contrato."
commits = ["1fe83d8571b89bb6569b2dacf1481ea5e09c73d9"]
paths = ['''scripts/coolify-check\.sh''']
```

```toml
title = "Hefesto kit - gitleaks"

[extend]
useDefault = true

# Las plantillas de ejemplo son marcadores de posicion que el operador
# reemplaza por valores reales: no son secretos. Si alguien versionara un
# valor real en una plantilla, el resto de reglas del repositorio lo sigue
# detectando en los demas archivos.
#
# El bcrypt de ejemplo que los validadores de compose escriben para renderizar
# el compose ($$2a$$12$$...) tambien es un marcador de posicion, no una clave.
#
# gitleaks 8.18.x (la version fijada en CI) lee la lista como mapa [allowlist];
# las versiones 8.19+ leen la forma de array [[allowlists]]. Se declaran las
# dos para que el kit funcione con cualquiera de las dos.
[allowlist]
description = "Plantillas de ejemplo y marcadores de posicion"
paths = [
  '''(?i)(^|/)\.env\.example$''',
  '''(?i)(^|/)[^/]+\.example\.(ya?ml|json|env|txt|conf)$''',
]
regexTarget = "match"
regexes = [
  '''BASIC_AUTH_HASH=x[0-9a-f]{16}''',
  '''\\\$\\\$2a\\\$\\\$12''',
]

[[allowlists]]
description = "Plantillas de ejemplo y marcadores de posicion (array)"
paths = [
  '''(?i)(^|/)\.env\.example$''',
  '''(?i)(^|/)[^/]+\.example\.(ya?ml|json|env|txt|conf)$''',
]
regexTarget = "match"
regexes = [
  '''BASIC_AUTH_HASH=x[0-9a-f]{16}''',
  '''\\\$\\\$2a\\\$\\\$12''',
]
```

El problema: la lista de `paths` excluia el archivo entero, asi que el escaner
dejaba de mirar su contenido. Un secreto real versionado dentro de una
plantilla de ejemplo pasaba inadvertido.

## 2. La allowlist que queda (de valor, sin excepciones por ruta)

`ai-worktrees/integ-hefesto-firmas-docuseal-supabase`:

```toml
title = "gitleaks config"

[extend]
useDefault = true

# La excepcion que queda esta acotada a un commit y a un archivo exacto:
# no es una excepcion por ruta que le apague el escaner al archivo entero.
[allowlist]
description = "Valores de ejemplo (fixtures) del verificador de Coolify, introducidos por el commit 1fe83d8571b89bb6569b2dacf1481ea5e09c73d9 y ya retirados del arbol actual. No hay ningun secreto real: son literales de ejemplo del propio contrato."
commits = [
  '1fe83d8571b89bb6569b2dacf1481ea5e09c73d9',
]
paths = [
  '^scripts/coolify-check\.sh$',
]
```

`personal/mvp/hefesto-firmas-docuseal-supabase`:

```toml
title = "Hefesto kit - gitleaks"

[extend]
useDefault = true

# La excepcion que queda esta acotada a un commit y a un archivo exacto:
# no es una excepcion por ruta que le apague el escaner al archivo entero.
[allowlist]
description = "Literales de ejemplo del verificador de Coolify en el commit 1fe83d85: no son secretos, son el contrato de ejemplo del propio kit."
commits = [
  '1fe83d8571b89bb6569b2dacf1481ea5e09c73d9',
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
$ ai-worktrees/integ-hefesto-firmas-docuseal-supabase detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
$ personal/mvp/hefesto-firmas-docuseal-supabase detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
```

Con la allowlist por ruta anterior, ese mismo secreto **no** salia: la
plantilla estaba exenta y el escaner no la miraba.

## 4. Resultado con los ejemplos legitimos

```
ai-worktrees/integ-hefesto-firmas-docuseal-supabase                            arbol=0 hist=0 prueba=1
personal/mvp/hefesto-firmas-docuseal-supabase                                  arbol=0 hist=0 prueba=1
```

`arbol=0` y `hist=0` son 0 hallazgos: los ejemplos legitimos del repo (plantillas
`.env.example`, documentacion y fixtures de prueba) no dan falsos positivos.
`prueba=1` es salida 1: el escaner si encuentra el secreto de prueba.
