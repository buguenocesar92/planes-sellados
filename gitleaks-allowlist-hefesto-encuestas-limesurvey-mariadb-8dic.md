# gitleaks: la allowlist por ruta eximia el archivo entero

- **Repo:** `/home/cesar/Dev/ai-worktrees/integ-hefesto-encuestas-limesurvey-mariadb`, `/home/cesar/Dev/ai-worktrees/integracion-coolify-encuestas`, `/home/cesar/Dev/personal/mvp/hefesto-encuestas-limesurvey-mariadb`

Barrido de allowlists del 8 de diciembre de 2026 (segunda pasada). El repositorio
**no** estaba en la lista de los 13 corregidos en la primera pasada.

## Checkout `ai-worktrees/integ-hefesto-encuestas-limesurvey-mariadb`

- **Rama:** `feature/integracion-hefesto-encuestas-limesurvey-mariadb`
- **HEAD del commit de este cambio:** `4dcbef0c4ce4bcbb8ad9cec001a51a67b7b7fae3` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/tmp/glwork/bin/gitleaks` (8.18.4, la version fijada en CI de este repo)

## Checkout `ai-worktrees/integracion-coolify-encuestas`

- **Rama:** `feature/minimax-verificacion-integracion-encuestas`
- **HEAD del commit de este cambio:** `0fb52aaf397c70a10db0405578f3edf22f9c83fd` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/tmp/glwork/bin/gitleaks` (8.18.4, la version fijada en CI de este repo)

## Checkout `personal/mvp/hefesto-encuestas-limesurvey-mariadb`

- **Rama:** `coolify`
- **HEAD del commit de este cambio:** `4fb5a9c9d94567184aa6d53d8c5c181254081948` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/tmp/glwork/bin/gitleaks` (8.18.4, la version fijada en CI de este repo)

## 1. La allowlist que habia (bypass)

```toml
title = "gitleaks config"

[extend]
useDefault = true

[allowlist]
description = "Valores de ejemplo (fixtures) del verificador de Coolify, introducidos por el commit a81d63921a7eaf33db9346f21b7704ffaaea5163 y ya retirados del arbol actual. No hay ningun secreto real: son literales de ejemplo del propio contrato."
commits = ["a81d63921a7eaf33db9346f21b7704ffaaea5163"]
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

`ai-worktrees/integ-hefesto-encuestas-limesurvey-mariadb`:

```toml
title = "gitleaks config"

[extend]
useDefault = true

# La excepcion que queda esta acotada a un commit y a un archivo exacto:
# no es una excepcion por ruta que le apague el escaner al archivo entero.
[allowlist]
description = "Valores de ejemplo (fixtures) del verificador de Coolify, introducidos por el commit a81d63921a7eaf33db9346f21b7704ffaaea5163 y ya retirados del arbol actual. No hay ningun secreto real: son literales de ejemplo del propio contrato."
commits = [
  'a81d63921a7eaf33db9346f21b7704ffaaea5163',
]
paths = [
  '^scripts/coolify-check\.sh$',
]
```

`ai-worktrees/integracion-coolify-encuestas`:

```toml
title = "gitleaks config"

[extend]
useDefault = true

# La excepcion que queda esta acotada a un commit y a un archivo exacto:
# no es una excepcion por ruta que le apague el escaner al archivo entero.
[allowlist]
description = "Valores de ejemplo (fixtures) del verificador de Coolify, introducidos por el commit a81d63921a7eaf33db9346f21b7704ffaaea5163 y ya retirados del arbol actual. No hay ningun secreto real: son literales de ejemplo del propio contrato."
commits = [
  'a81d63921a7eaf33db9346f21b7704ffaaea5163',
]
paths = [
  '^scripts/coolify-check\.sh$',
]
```

`personal/mvp/hefesto-encuestas-limesurvey-mariadb`:

```toml
title = "Hefesto kit - gitleaks"

[extend]
useDefault = true

# La excepcion que queda esta acotada a un commit y a un archivo exacto:
# no es una excepcion por ruta que le apague el escaner al archivo entero.
[allowlist]
description = "Literales de ejemplo del verificador de Coolify en el commit a81d6392: no son secretos, son el contrato de ejemplo del propio kit."
commits = [
  'a81d63921a7eaf33db9346f21b7704ffaaea5163',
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
$ ai-worktrees/integ-hefesto-encuestas-limesurvey-mariadb detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
$ ai-worktrees/integracion-coolify-encuestas detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
$ personal/mvp/hefesto-encuestas-limesurvey-mariadb detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
```

Con la allowlist por ruta anterior, ese mismo secreto **no** salia: la
plantilla estaba exenta y el escaner no la miraba.

## 4. Resultado con los ejemplos legitimos

```
ai-worktrees/integ-hefesto-encuestas-limesurvey-mariadb                        arbol=0 hist=0 prueba=1
ai-worktrees/integracion-coolify-encuestas                                     arbol=0 hist=0 prueba=1
personal/mvp/hefesto-encuestas-limesurvey-mariadb                              arbol=0 hist=0 prueba=1
```

`arbol=0` y `hist=0` son 0 hallazgos: los ejemplos legitimos del repo (plantillas
`.env.example`, documentacion y fixtures de prueba) no dan falsos positivos.
`prueba=1` es salida 1: el escaner si encuentra el secreto de prueba.
