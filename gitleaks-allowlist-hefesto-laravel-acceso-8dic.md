# gitleaks: la allowlist por ruta eximia el archivo entero

- **Repo:** `/home/cesar/Dev/ai-worktrees/acceso-seguridad-hallazgos-5dic`, `/home/cesar/Dev/ai-worktrees/hefesto-laravel-acceso-org`

Barrido de allowlists del 8 de diciembre de 2026 (segunda pasada). El repositorio
**no** estaba en la lista de los 13 corregidos en la primera pasada.

## Checkout `ai-worktrees/acceso-seguridad-hallazgos-5dic`

- **Rama:** `bugfix/acceso-hallazgos-seguridad-5dic`
- **HEAD del commit de este cambio:** `33f8df4613bb672c349d21030465adfa95d9cd67` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/home/cesar/.local/bin/gitleaks` (8.30.1: este repo no tiene gitleaks fijado en CI)

## Checkout `ai-worktrees/hefesto-laravel-acceso-org`

- **Rama:** `bugfix/paquetes-en-la-organizacion`
- **HEAD del commit de este cambio:** `8f7bfbc69499f6ba552b533b8516470be227e0b8` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/home/cesar/.local/bin/gitleaks` (8.30.1: este repo no tiene gitleaks fijado en CI)

## 1. La allowlist que habia (bypass)

```toml
# Configuración del escáner de secretos.
#
# Parte de las reglas por defecto de gitleaks y solo agrega excepciones para
# lo que NO es una credencial: datos ficticios de las pruebas. La lista se
# mantiene corta a propósito: cada excepción es un lugar donde el escáner deja
# de mirar.
[extend]
useDefault = true

[allowlist]
description = "Valores ficticios de las pruebas"
paths = [
    '''(^|/)tests/''',
    # Los candados son pruebas que viven en src/ para que los adoptantes las
    # instalen: llevan las mismas contraseñas de mentira que cualquier test.
    '''(^|/)src/Candados/''',
]
```

El problema: la lista de `paths` excluia el archivo entero, asi que el escaner
dejaba de mirar su contenido. Un secreto real versionado dentro de una
plantilla de ejemplo pasaba inadvertido.

## 2. La allowlist que queda (de valor, sin excepciones por ruta)

`ai-worktrees/acceso-seguridad-hallazgos-5dic`:

```toml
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
  '''Prueba-Segura-2026-x9''',
]
```

`ai-worktrees/hefesto-laravel-acceso-org`:

```toml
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
  '''Prueba-Segura-2026-x9''',
]
```

## 3. Evidencia: el escaner sigue detectando un secreto de prueba

Se metio temporalmente en una plantilla `.env.example` un valor de aspecto
real (`GITHUB_TOKEN=ghp_9Kx2mQ7pR4tY8vW1nB6cZ3dF5gH0jL`) y se escaneo con la configuracion nueva. La prueba se hizo
sobre una copia temporal del contenido versionado (`git archive HEAD`), que se
borra al terminar: en el arbol de trabajo no queda ningun secreto, ni de prueba.

```
$ ai-worktrees/acceso-seguridad-hallazgos-5dic detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
$ ai-worktrees/hefesto-laravel-acceso-org detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
```

Con la allowlist por ruta anterior, ese mismo secreto **no** salia: la
plantilla estaba exenta y el escaner no la miraba.

## 4. Resultado con los ejemplos legitimos

```
ai-worktrees/acceso-seguridad-hallazgos-5dic                                   arbol=0 hist=0 prueba=1
ai-worktrees/hefesto-laravel-acceso-org                                        arbol=0 hist=0 prueba=1
```

`arbol=0` y `hist=0` son 0 hallazgos: los ejemplos legitimos del repo (plantillas
`.env.example`, documentacion y fixtures de prueba) no dan falsos positivos.
`prueba=1` es salida 1: el escaner si encuentra el secreto de prueba.
