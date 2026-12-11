# gitleaks: la allowlist por ruta eximia el archivo entero

- **Repo:** `/home/cesar/Dev/ai-worktrees/integ-hefesto-diagramas-drawio`, `/home/cesar/Dev/personal/mvp/hefesto-diagramas-drawio`

Barrido de allowlists del 8 de diciembre de 2026 (segunda pasada). El repositorio
**no** estaba en la lista de los 13 corregidos en la primera pasada.

## Checkout `ai-worktrees/integ-hefesto-diagramas-drawio`

- **Rama:** `feature/integracion-hefesto-diagramas-drawio`
- **HEAD del commit de este cambio:** `efe17e8645e8aa658f80f0ca65b938df417a8e5f` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/tmp/glwork/bin/gitleaks` (8.18.4, la version fijada en CI de este repo)

## Checkout `personal/mvp/hefesto-diagramas-drawio`

- **Rama:** `feature/integracion-grupo-a-drawio`
- **HEAD del commit de este cambio:** `dc99943a584ad27c06e7095b187a17c8f2034a50` — commit local, sin push, sin PR y sin merge.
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
# Solo se declara la forma de mapa [allowlist]: es la que aceptan TODAS las
# versiones de gitleaks (8.18.x, la fijada en CI, y 8.19+). Declarar las dos
# formas a la vez rompe el escaneo: desde 8.19, gitleaks rechaza la
# configuracion con "[allowlist] is deprecated, it cannot be used alongside
# [[allowlists]]" y sale con codigo 1 sin escanear nada. La forma de array
# [[allowlists]] no se puede usar sola porque 8.18.x no la entiende.
[allowlist]
description = "Plantillas de ejemplo"
paths = [
  '''(?i)(^|/)\.env\.example$''',
  '''(?i)(^|/)[^/]+\.example\.(ya?ml|json|env|txt|conf)$''',
]
```

El problema: la lista de `paths` excluia el archivo entero, asi que el escaner
dejaba de mirar su contenido. Un secreto real versionado dentro de una
plantilla de ejemplo pasaba inadvertido.

## 2. La allowlist que queda (de valor, sin excepciones por ruta)

`ai-worktrees/integ-hefesto-diagramas-drawio`:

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
  '''REEMPLAZAR[A-Z0-9_]*''',
]
```

`personal/mvp/hefesto-diagramas-drawio`:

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
# Sin excepciones: este repo no versiona marcadores de posicion que se
# parezcan a una credencial. La lista queda vacia a proposito: la primera
# excepcion que aparezca debe ser una decision consciente y documentada.
```

## 3. Evidencia: el escaner sigue detectando un secreto de prueba

Se metio temporalmente en una plantilla `.env.example` un valor de aspecto
real (`GITHUB_TOKEN=ghp_9Kx2mQ7pR4tY8vW1nB6cZ3dF5gH0jL`) y se escaneo con la configuracion nueva. La prueba se hizo
sobre una copia temporal del contenido versionado (`git archive HEAD`), que se
borra al terminar: en el arbol de trabajo no queda ningun secreto, ni de prueba.

```
$ ai-worktrees/integ-hefesto-diagramas-drawio detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
$ personal/mvp/hefesto-diagramas-drawio detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
```

Con la allowlist por ruta anterior, ese mismo secreto **no** salia: la
plantilla estaba exenta y el escaner no la miraba.

## 4. Resultado con los ejemplos legitimos

```
ai-worktrees/integ-hefesto-diagramas-drawio                                    arbol=0 hist=0 prueba=1
personal/mvp/hefesto-diagramas-drawio                                          arbol=0 hist=0 prueba=1
```

`arbol=0` y `hist=0` son 0 hallazgos: los ejemplos legitimos del repo (plantillas
`.env.example`, documentacion y fixtures de prueba) no dan falsos positivos.
`prueba=1` es salida 1: el escaner si encuentra el secreto de prueba.

## 5. Notas

- `personal/mvp/hefesto-diagramas-drawio`: la rama cambio durante el barrido (de `coolify` a `feature/integracion-grupo-a-drawio`): otra sesion movio el checkout. El commit quedo en `feature/integracion-grupo-a-drawio`.
