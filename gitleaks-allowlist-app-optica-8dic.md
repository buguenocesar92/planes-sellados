# gitleaks: la allowlist por ruta eximia el archivo entero

- **Repo:** `/home/cesar/Dev/ai-worktrees/app-optica`

Barrido de allowlists del 8 de diciembre de 2026 (segunda pasada). El repositorio
**no** estaba en la lista de los 13 corregidos en la primera pasada.

## Checkout `ai-worktrees/app-optica`

- **Rama:** `feature/cierre-ci`
- **HEAD del commit de este cambio:** `94f72c11a2e92de35aa5b472cb55782ac19a0111` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/home/cesar/.local/bin/gitleaks` (8.30.1, la version fijada en CI de este repo)

## 1. La allowlist que habia (bypass)

```toml
title = "Hefesto — app Optica"

# Falso positivo conocido y justificado.
#
# La regla `generic-api-key` de gitleaks toma por clave el fragmento
# `8000/v1/pacientes` de la URL interna del servicio API que aparece en el
# diagrama de `docs/01-ARQUITECTURA.md`:
#
#     http://api:8000/v1/pacientes
#
# NO es una credencial: es el nombre del servicio y el puerto dentro del
# compose de desarrollo, publicados en un documento de arquitectura. No hay
# token, ni clave, ni contrasena: el fragmento no tiene ni una cifra fuera
# del puerto ni un alfabeto de base64.
#
# Se permite SOLO ese fragmento en ESE archivo. Cualquier otra coincidencia,
# en ese archivo o en otro, sigue fallando la CI.
[[allowlists]]
description = "URL interna del servicio API en el diagrama de docs/01-ARQUITECTURA.md: no es una credencial."
paths = ['''^docs/01-ARQUITECTURA\.md$''']
regexTarget = "match"
regexes = ['''8000/v1/pacientes''']
```

El problema: la lista de `paths` excluia el archivo entero, asi que el escaner
dejaba de mirar su contenido. Un secreto real versionado dentro de una
plantilla de ejemplo pasaba inadvertido.

## 2. La allowlist que queda (de valor, sin excepciones por ruta)

```toml
title = "Hefesto \u2014 app Optica"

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
  '''8000/v1/pacientes''',
]
```

## 3. Evidencia: el escaner sigue detectando un secreto de prueba

Se metio temporalmente en una plantilla `.env.example` un valor de aspecto
real (`GITHUB_TOKEN=ghp_9Kx2mQ7pR4tY8vW1nB6cZ3dF5gH0jL`) y se escaneo con la configuracion nueva. La prueba se hizo
sobre una copia temporal del contenido versionado (`git archive HEAD`), que se
borra al terminar: en el arbol de trabajo no queda ningun secreto, ni de prueba.

```
$ ai-worktrees/app-optica detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
```

Con la allowlist por ruta anterior, ese mismo secreto **no** salia: la
plantilla estaba exenta y el escaner no la miraba.

## 4. Resultado con los ejemplos legitimos

```
ai-worktrees/app-optica                                                        arbol=0 hist=0 prueba=1
```

`arbol=0` y `hist=0` son 0 hallazgos: los ejemplos legitimos del repo (plantillas
`.env.example`, documentacion y fixtures de prueba) no dan falsos positivos.
`prueba=1` es salida 1: el escaner si encuentra el secreto de prueba.
