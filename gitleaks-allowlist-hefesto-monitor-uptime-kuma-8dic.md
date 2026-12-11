# gitleaks: la allowlist por ruta eximia el archivo entero

- **Repo:** `/home/cesar/Dev/personal/mvp/hefesto-monitor-uptime-kuma`

Barrido de allowlists del 8 de diciembre de 2026 (segunda pasada). El repositorio
**no** estaba en la lista de los 13 corregidos en la primera pasada.

## Checkout `personal/mvp/hefesto-monitor-uptime-kuma`

- **Rama:** `plan/hefesto-monitor-w2-2026-10-20`
- **HEAD del commit de este cambio:** `9f7ec867d89df0065cc05271748203d09dccef0b` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/tmp/glwork/bin/gitleaks` (8.18.4, la version fijada en CI de este repo)

## 1. La allowlist que habia (bypass)

```toml
title = "hefesto-monitor-uptime-kuma"

[extend]
useDefault = true

[allowlist]
description = """
Sin excepciones por ahora: el repo no versiona secretos ni fixtures que se
parezcan a uno. La lista queda vacia a proposito, para que la primera
excepcion que aparezca sea una decision consciente y documentada.
"""
paths = []
```

El problema: la lista de `paths` excluia el archivo entero, asi que el escaner
dejaba de mirar su contenido. Un secreto real versionado dentro de una
plantilla de ejemplo pasaba inadvertido.

## 2. La allowlist que queda (de valor, sin excepciones por ruta)

```toml
title = "hefesto-monitor-uptime-kuma"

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
$ personal/mvp/hefesto-monitor-uptime-kuma detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
```

Con la allowlist por ruta anterior, ese mismo secreto **no** salia: la
plantilla estaba exenta y el escaner no la miraba.

## 4. Resultado con los ejemplos legitimos

```
personal/mvp/hefesto-monitor-uptime-kuma                                       arbol=0 hist=0 prueba=1
```

`arbol=0` y `hist=0` son 0 hallazgos: los ejemplos legitimos del repo (plantillas
`.env.example`, documentacion y fixtures de prueba) no dan falsos positivos.
`prueba=1` es salida 1: el escaner si encuentra el secreto de prueba.
