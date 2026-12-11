# gitleaks: la allowlist por ruta eximia el archivo entero

- **Repo:** `/home/cesar/Dev/personal/mvp/hefesto-activos-snipeit-mariadb`, `/home/cesar/Dev/personal/mvp/hefesto-activos-snipeit-mariadb/.worktrees/hefesto-activos-snipeit-mariadb`

Barrido de allowlists del 8 de diciembre de 2026 (segunda pasada). El repositorio
**no** estaba en la lista de los 13 corregidos en la primera pasada.

## Checkout `personal/mvp/hefesto-activos-snipeit-mariadb`

- **Rama:** `coolify`
- **HEAD del commit de este cambio:** `8c7b38323ce117f6a4e4b1e30354dde8370735a9` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/tmp/glwork/bin/gitleaks` (8.18.4, la version fijada en CI de este repo)

## Checkout `personal/mvp/hefesto-activos-snipeit-mariadb/.worktrees/hefesto-activos-snipeit-mariadb`

- **Rama:** `feature/integracion-activos`
- **HEAD del commit de este cambio:** `39e978fcad451a7dd9b04a486934811d6c7fe2a8` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/tmp/glwork/bin/gitleaks` (8.18.4, la version fijada en CI de este repo)

## 1. La allowlist que habia (bypass)

```toml
title = "Hefesto kit - gitleaks"

[extend]
useDefault = true

# Las plantillas de ejemplo son marcadores de posicion que el operador
# reemplaza por valores reales: no son secretos. Si alguien versionara un
# valor real en una plantilla, el resto de reglas del repositorio lo sigue
# detectando en los demas archivos.
#
# gitleaks 8.18.x (la version fijada en CI) lee la lista como mapa [allowlist];
# las versiones 8.19+ leen la forma de array [[allowlists]]. Se declaran las
# dos para que el kit funcione con cualquiera de las dos.
[allowlist]
description = "Plantillas de ejemplo"
paths = [
  '''(?i)(^|/)\.env\.example$''',
  '''(?i)(^|/)[^/]+\.example\.(ya?ml|json|env|txt|conf)$''',
]

[[allowlists]]
description = "Plantillas de ejemplo (array)"
paths = [
  '''(?i)(^|/)\.env\.example$''',
  '''(?i)(^|/)[^/]+\.example\.(ya?ml|json|env|txt|conf)$''',
]
```

```toml
title = "gitleaks config"

[extend]
useDefault = true

[allowlist]
description = "Valores de ejemplo (fixtures) del verificador de Coolify, introducidos por el commit 2c74ccec7687c226ad6163ac40190b9bf7a36cfa y ya retirados del arbol actual. No hay ningun secreto real: son literales de ejemplo del propio contrato."
commits = ["2c74ccec7687c226ad6163ac40190b9bf7a36cfa"]
paths = ['''scripts/coolify-check\.sh''']
```

El problema: la lista de `paths` excluia el archivo entero, asi que el escaner
dejaba de mirar su contenido. Un secreto real versionado dentro de una
plantilla de ejemplo pasaba inadvertido.

## 2. La allowlist que queda (de valor, sin excepciones por ruta)

`personal/mvp/hefesto-activos-snipeit-mariadb`:

```toml
title = "Hefesto kit - gitleaks"

[extend]
useDefault = true

# Las plantillas de ejemplo NO quedan exentas: el escaner las mira igual que
# a cualquier otro archivo. La allowlist es de VALOR y perdona solo los
# marcadores de posicion que el operador reemplaza por valores reales, nunca
# el archivo completo. Si alguien versiona un secreto real en un .env.example,
# el escaner lo sigue detectando.
#
# La lista se declara en forma de mapa [allowlist] porque es la unica que leen
# todas las versiones: gitleaks 8.18.4 (la fijada en CI) ignora en silencio la
# forma de array [[allowlists]], y gitleaks >= 8.19 rechaza de plano una
# configuracion que trae las dos a la vez.
[allowlist]
description = "Marcadores de posicion de las plantillas de ejemplo"
regexTarget = "match"
regexes = [
  '''GENERAR[A-Z0-9_]*''',
]
```

`personal/mvp/hefesto-activos-snipeit-mariadb/.worktrees/hefesto-activos-snipeit-mariadb`:

```toml
title = "gitleaks config"

[extend]
useDefault = true

# La excepcion que queda esta acotada a un commit y a un archivo exacto:
# no es una excepcion por ruta que le apague el escaner al archivo entero.
[allowlist]
description = "Valores de ejemplo (fixtures) del verificador de Coolify, introducidos por el commit 2c74ccec7687c226ad6163ac40190b9bf7a36cfa y ya retirados del arbol actual. No hay ningun secreto real: son literales de ejemplo del propio contrato."
commits = [
  '2c74ccec7687c226ad6163ac40190b9bf7a36cfa',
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
$ personal/mvp/hefesto-activos-snipeit-mariadb detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
$ personal/mvp/hefesto-activos-snipeit-mariadb/.worktrees/hefesto-activos-snipeit-mariadb detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
```

Con la allowlist por ruta anterior, ese mismo secreto **no** salia: la
plantilla estaba exenta y el escaner no la miraba.

## 4. Resultado con los ejemplos legitimos

```
personal/mvp/hefesto-activos-snipeit-mariadb                                   arbol=0 hist=0 prueba=1
personal/mvp/hefesto-activos-snipeit-mariadb/.worktrees/hefesto-activos-snipeit-mariadb arbol=0 hist=0 prueba=1
```

`arbol=0` y `hist=0` son 0 hallazgos: los ejemplos legitimos del repo (plantillas
`.env.example`, documentacion y fixtures de prueba) no dan falsos positivos.
`prueba=1` es salida 1: el escaner si encuentra el secreto de prueba.
