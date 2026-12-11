# gitleaks: la allowlist por ruta eximia el archivo entero

- **Repo:** `/home/cesar/Dev/ai-worktrees/hefesto-suscripciones-wallos-sqlite-integracion-5dic`
- **Rama:** `feature/integracion-wallos`
- **HEAD:** `82522f745810cf49b0edd2f9d990beb2de051e9f` — commit local, sin push, sin PR y sin merge.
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
# las versiones 8.19+ leen la forma de array [[allowlists]]. Se declara solo la
# forma de mapa porque gitleaks >= 8.19 rechaza de plano una configuracion que
# trae las dos a la vez ("[allowlist] is deprecated, it cannot be used alongside
# [[allowlists]]") y el escaner no arranca. La forma de mapa la leen todas las
# versiones, incluida la fijada en CI.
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

```toml
title = "Hefesto kit - gitleaks"

[extend]
useDefault = true
```

Este kit no usa marcadores de relleno: sus variables no llevan secreto (URL publica, prefijo de volumen y un confirmacion). La allowlist quedo vacia a proposito: no hay nada que perdonar y el escaner ve las plantillas enteras.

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
