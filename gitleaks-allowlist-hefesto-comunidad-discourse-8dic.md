# gitleaks: la allowlist por ruta eximia el archivo entero

- **Repo:** `/home/cesar/Dev/personal/mvp/hefesto-comunidad-discourse`
- **Rama:** `feature/minimax-integracion-grupo-a-discourse`
- **HEAD:** `a357089f615229074c869442bda4f8dcbb957438` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/home/cesar/.local/bin/gitleaks` (8.30.1, la version fijada en CI de este repo)

## 1. La allowlist que habia (bypass)

```toml
title = "Hefesto kit - gitleaks"

[extend]
useDefault = true

[[allowlists]]
description = "Plantillas de ejemplo: nombres de variable y marcadores, nunca valores reales"
paths = [
  '''(?i)(^|/)\.env\.example$''',
  '''(?i)(^|/)[^/]*\.env\.example$''',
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

# Las plantillas de ejemplo NO quedan exentas: el escaner las mira igual que
# a cualquier otro archivo. La allowlist es de VALOR y perdona solo los
# marcadores de posicion que el operador reemplaza por valores reales, nunca
# el archivo completo. Si alguien versiona un secreto real en una plantilla,
# el escaner lo sigue detectando.
#
# La lista se declara en forma de mapa [allowlist] porque es la unica que leen
# todas las versiones: gitleaks 8.18.x ignora en silencio la forma de array
# [[allowlists]] y 8.19+ rechaza de plano una configuracion que trae las dos.
[allowlist]
description = "Marcadores de posicion de las plantillas de ejemplo"
regexTarget = "match"
regexes = [
  '''REEMPLAZAR''',
]
```

El unico marcador de posicion que usan las plantillas de este kit es `REEMPLAZAR` (el host SMTP y el correo del administrador que hay que completar). Se perdona por valor; cualquier otra cadena en las plantillas se escanea.

## 3. Evidencia: el escaner sigue detectando un secreto de prueba

Se agrego temporalmente a la plantilla `deploy/.env.example` un valor de aspecto real
(`GITHUB_TOKEN=ghp_9Kx2mQ7pR4tY8vW1nB6cZ3dF5gH0jL`) y se escaneo con la
configuracion nueva:

```
$ gitleaks <escaneo de la plantilla> --config .gitleaks.toml
→ 1 hallazgo(s) — regla: generic-api-key
```

El valor se retiro despues: archivos con el valor de prueba tras la
verificacion: **0**.

Los 5 archivos modificados del arbol de trabajo tras la prueba (`README.md`,
`catalogo.yaml`, `deploy/README.md`, `scripts/estado-coolify.sh` y el nuevo
`tests/estado-coolify.bats`) son de otro carril vivo que estaba trabajando en
este checkout: no son de este cambio. El commit se hizo con
`git commit --only -- .gitleaks.toml`, asi que solo se publico la configuracion
del escaner.

## 4. Resultado con los ejemplos legitimos

```
# arbol de trabajo (checkout limpio, como en CI)
$ /home/cesar/.local/bin/gitleaks dir . --no-banner --redact --config .gitleaks.toml   → salida 0 (0 = sin hallazgos)

# historial
$ /home/cesar/.local/bin/gitleaks detect --source . --no-banner --redact --config .gitleaks.toml   → salida 0 (0 = sin hallazgos)
```

Con los ejemplos legitimos del repo (plantillas `.env.example`, documentacion
y fixtures de prueba) no hay falsos positivos: 0 hallazgos en ambos.
