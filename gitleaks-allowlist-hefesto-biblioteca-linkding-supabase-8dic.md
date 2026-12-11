# gitleaks: la allowlist por ruta eximia el archivo entero

- **Repo:** `/home/cesar/Dev/personal/mvp/.worktrees/hefesto-biblioteca-linkding-supabase`, `/home/cesar/Dev/personal/mvp/hefesto-biblioteca-linkding-supabase`

Barrido de allowlists del 8 de diciembre de 2026 (segunda pasada). El repositorio
**no** estaba en la lista de los 13 corregidos en la primera pasada.

## Checkout `personal/mvp/hefesto-biblioteca-linkding-supabase`

- **Rama:** `coolify`
- **HEAD del commit de este cambio:** `a0170b57b58bd722b451628be9dfc5e2efdc05e2` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/tmp/glwork/bin/gitleaks` (8.18.4, la version fijada en CI de este repo)

## Checkout `personal/mvp/.worktrees/hefesto-biblioteca-linkding-supabase`

- **Rama:** `feature/integracion-5dic`
- **HEAD del commit de este cambio:** `675b8ca0333d5775ef3e2516c44485242d743677` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/tmp/glwork/bin/gitleaks` (8.18.4, la version fijada en CI de este repo)

## 1. La allowlist que habia (bypass)

```toml
title = "hefesto-biblioteca-linkding-supabase - gitleaks"

[extend]
useDefault = true

# Plantillas de ejemplo: marcadores de posicion que el operador reemplaza.
# gitleaks 8.18.x lee la lista como mapa [allowlist]; 8.19+ como array
# [[allowlists]]. Se declaran las dos.
[allowlist]
description = "Plantillas de ejemplo y marcadores de posicion"
paths = [
  '''(?i)(^|/)\.env\.example$''',
  '''(?i)(^|/)[^/]+\.example\.(ya?ml|json|env|txt|conf)$''',
]
regexTarget = "match"
regexes = [
  '''DB_PASSWORD=GENERAR''',
]

[[allowlists]]
description = "Plantillas de ejemplo y marcadores de posicion (array)"
paths = [
  '''(?i)(^|/)\.env\.example$''',
  '''(?i)(^|/)[^/]+\.example\.(ya?ml|json|env|txt|conf)$''',
]
regexTarget = "match"
regexes = [
  '''DB_PASSWORD=GENERAR''',
]
```

El problema: la lista de `paths` excluia el archivo entero, asi que el escaner
dejaba de mirar su contenido. Un secreto real versionado dentro de una
plantilla de ejemplo pasaba inadvertido.

## 2. La allowlist que queda (de valor, sin excepciones por ruta)

`personal/mvp/hefesto-biblioteca-linkding-supabase`:

```toml
title = "hefesto-biblioteca-linkding-supabase - gitleaks"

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
  '''DB_PASSWORD=GENERAR''',
  '''GENERAR[A-Z0-9_]*''',
  '''REEMPLAZAR[A-Z0-9_]*''',
]
```

`personal/mvp/.worktrees/hefesto-biblioteca-linkding-supabase`:

```toml
title = "hefesto-biblioteca-linkding-supabase - gitleaks"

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
  '''DB_PASSWORD=GENERAR''',
  '''GENERAR[A-Z0-9_]*''',
  '''REEMPLAZAR[A-Z0-9_]*''',
]
```

## 3. Evidencia: el escaner sigue detectando un secreto de prueba

Se metio temporalmente en una plantilla `.env.example` un valor de aspecto
real (`GITHUB_TOKEN=ghp_9Kx2mQ7pR4tY8vW1nB6cZ3dF5gH0jL`) y se escaneo con la configuracion nueva. La prueba se hizo
sobre una copia temporal del contenido versionado (`git archive HEAD`), que se
borra al terminar: en el arbol de trabajo no queda ningun secreto, ni de prueba.

```
$ personal/mvp/hefesto-biblioteca-linkding-supabase detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
$ personal/mvp/.worktrees/hefesto-biblioteca-linkding-supabase detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
```

Con la allowlist por ruta anterior, ese mismo secreto **no** salia: la
plantilla estaba exenta y el escaner no la miraba.

## 4. Resultado con los ejemplos legitimos

```
personal/mvp/hefesto-biblioteca-linkding-supabase                              arbol=0 hist=0 prueba=1
personal/mvp/.worktrees/hefesto-biblioteca-linkding-supabase                   arbol=0 hist=0 prueba=1
```

`arbol=0` y `hist=0` son 0 hallazgos: los ejemplos legitimos del repo (plantillas
`.env.example`, documentacion y fixtures de prueba) no dan falsos positivos.
`prueba=1` es salida 1: el escaner si encuentra el secreto de prueba.
