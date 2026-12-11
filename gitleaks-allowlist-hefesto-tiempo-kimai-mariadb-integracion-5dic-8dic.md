# gitleaks: la allowlist por ruta eximia el archivo entero

- **Repo:** `/home/cesar/Dev/ai-worktrees/hefesto-tiempo-kimai-mariadb-integracion-5dic`
- **Rama:** `feature/integracion-catalogo-5dic`
- **HEAD:** `d1d627d3f3e730913282c56e0b370a3c0606fb71` — commit local, sin push, sin PR y sin merge.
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
# El bcrypt de ejemplo que los validadores de compose escriben para renderizar
# el compose ($$2a$$12$$...) tambien es un marcador de posicion, no una clave.
#
# Solo se declara el mapa [allowlist]: es la forma que lee gitleaks 8.18.4 (la
# version fijada en CI) y la que siguen aceptando las 8.19+. Declarar a la vez
# [allowlist] y [[allowlists]] hace que gitleaks 8.30 rechace el archivo.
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
```

El problema: la lista de `paths` excluia el archivo entero, asi que el escaner
dejaba de mirar su contenido. Un secreto real versionado dentro de una
plantilla de ejemplo pasaba inadvertido.

## 2. La allowlist que queda (de valor, sin excepciones por ruta)

```toml
title = "Hefesto kit - gitleaks"

[extend]
useDefault = true
```

Este kit no usa marcadores de relleno con forma de secreto: sus variables quedan vacias en la plantilla y el resto son nombres de host, de proxy o de transporte. La allowlist quedo vacia a proposito: no hay nada que perdonar y el escaner ve las plantillas enteras.

## 3. Evidencia: el escaner sigue detectando un secreto de prueba

Se agrego temporalmente a la plantilla `.env.example` un valor de aspecto real
(`GITHUB_TOKEN=ghp_9Kx2mQ7pR4tY8vW1nB6cZ3dF5gH0jL`) y se escaneo con la
configuracion nueva:

```
$ gitleaks <escaneo de la plantilla> --config .gitleaks.toml
→ 1 hallazgo(s) — regla: generic-api-key
```

El valor se retiro despues: archivos con el valor de prueba tras la
verificacion: **0**. Archivos modificados en el arbol de trabajo tras
la prueba: **0**.

## 4. Resultado con los ejemplos legitimos

```
# arbol de trabajo (checkout limpio, como en CI)
$ /tmp/glwork/bin/gitleaks detect --no-git --source . --no-banner --redact --config .gitleaks.toml   → salida 0 (0 = sin hallazgos)

# historial
$ /tmp/glwork/bin/gitleaks detect --source . --no-banner --redact --config .gitleaks.toml   → salida 0 (0 = sin hallazgos)
```

Con los ejemplos legitimos del repo (plantillas `.env.example`, documentacion
y fixtures de prueba) no hay falsos positivos: 0 hallazgos en ambos.
