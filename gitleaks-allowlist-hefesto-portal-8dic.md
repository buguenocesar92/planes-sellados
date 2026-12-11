# gitleaks: la allowlist por ruta eximia el archivo entero

- **Repo:** `/home/cesar/Dev/ai-worktrees/portal-37`, `/home/cesar/Dev/ai-worktrees/portal-subdominio`

Barrido de allowlists del 8 de diciembre de 2026 (segunda pasada). El repositorio
**no** estaba en la lista de los 13 corregidos en la primera pasada.

## Checkout `ai-worktrees/portal-37`

- **Rama:** `feature/signudoc-cliente-37`
- **HEAD del commit de este cambio:** `bf0e2cb0d49abdc03b930fe5e5633eabc04c4849` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/home/cesar/.local/bin/gitleaks` (8.30.1, la version fijada en CI de este repo)

## Checkout `ai-worktrees/portal-subdominio`

- **Rama:** `(HEAD desacoplado)`
- **HEAD del commit de este cambio:** `bfcdb7653bfe274c2d2633b28181e6de3fadd859` — commit local, sin push, sin PR y sin merge.
- **Version del escaner usada para verificar:** `/home/cesar/.local/bin/gitleaks` (8.30.1, la version fijada en CI de este repo)

## 1. La allowlist que habia (bypass)

```toml
# Configuración del escáner de secretos.
#
# Parte de las reglas por defecto de gitleaks y solo agrega excepciones para
# lo que NO es una credencial: ejemplos de documentación y datos de prueba.
# La lista se mantiene corta a propósito: cada excepción es un lugar donde el
# escáner deja de mirar.
[extend]
useDefault = true

[allowlist]
description = "Ejemplos de documentación y valores ficticios de las pruebas"
paths = [
    # Las skills y los planes de trabajo llevan ejemplos de credenciales dentro
    # del texto: son material de lectura, no configuración que se ejecute.
    '''\.claude/skills/''',
    # Las skills que instala Laravel Boost (`.agents/skills/`) son el mismo
    # material que las de `.claude/skills/`: guías con ejemplos de un `.env`
    # comprometido (STRIPE_SECRET=… en laravel-best-practices/rules/config.md)
    # para explicar por qué NO hay que hacerlo. Valores de manual, no secretos.
    '''\.agents/skills/''',
    '''(^|/)docs/''',
    '''(^|/)tests/''',
    '''\.env\.example$''',
    # Entornos virtuales de Python que quedaron dentro del repo: es código de
    # terceros, y sus cadenas de ejemplo no son secretos de este proyecto.
    '''(^|/)\.?[a-z-]*venv/''',
    '''(^|/)node_modules/''',
]
```

El problema: la lista de `paths` excluia el archivo entero, asi que el escaner
dejaba de mirar su contenido. Un secreto real versionado dentro de una
plantilla de ejemplo pasaba inadvertido.

## 2. La allowlist que queda (de valor, sin excepciones por ruta)

`ai-worktrees/portal-37`:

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
  '''sk_live_abc123''',
  '''AKIAIOSFODNN7EXAMPLE''',
  '''sk-abcdef1234567890abcdef''',
  '''idemp-123456789''',
  '''pi_123_secret_xyz''',
  '''s3cr3t0-de-prueba-s3cr3t0-de-prueba-0123''',
  '''otro-secreto-cualquiera-0123456789''',
  '''equivocada-123456''',
  '''una-contrasena-larga-42''',
  '''USER_TOKEN''',
  '''invalid_token_here''',
  '''whsec_test_secret_key_12345''',
  '''target\.example\.com''',
]
```

`ai-worktrees/portal-subdominio`:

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
  '''sk_live_abc123''',
  '''AKIAIOSFODNN7EXAMPLE''',
  '''sk-abcdef1234567890abcdef''',
  '''idemp-123456789''',
  '''pi_123_secret_xyz''',
  '''s3cr3t0-de-prueba-s3cr3t0-de-prueba-0123''',
  '''otro-secreto-cualquiera-0123456789''',
  '''equivocada-123456''',
  '''una-contrasena-larga-42''',
  '''USER_TOKEN''',
  '''invalid_token_here''',
  '''whsec_test_secret_key_12345''',
  '''target\.example\.com''',
]
```

## 3. Evidencia: el escaner sigue detectando un secreto de prueba

Se metio temporalmente en una plantilla `.env.example` un valor de aspecto
real (`GITHUB_TOKEN=ghp_9Kx2mQ7pR4tY8vW1nB6cZ3dF5gH0jL`) y se escaneo con la configuracion nueva. La prueba se hizo
sobre una copia temporal del contenido versionado (`git archive HEAD`), que se
borra al terminar: en el arbol de trabajo no queda ningun secreto, ni de prueba.

```
$ ai-worktrees/portal-37 detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
$ ai-worktrees/portal-subdominio detect --no-git --source <copia temporal> --config .gitleaks.toml   -> salida 1 (1 hallazgo)
```

Con la allowlist por ruta anterior, ese mismo secreto **no** salia: la
plantilla estaba exenta y el escaner no la miraba.

## 4. Resultado con los ejemplos legitimos

```
ai-worktrees/portal-37                                                         arbol=0 hist=0 prueba=1
ai-worktrees/portal-subdominio                                                 arbol=0 hist=0 prueba=1
```

`arbol=0` y `hist=0` son 0 hallazgos: los ejemplos legitimos del repo (plantillas
`.env.example`, documentacion y fixtures de prueba) no dan falsos positivos.
`prueba=1` es salida 1: el escaner si encuentra el secreto de prueba.

## 5. Notas

- `ai-worktrees/portal-subdominio` esta en HEAD desacoplado: el commit queda en ese worktree y hay que crear una rama para publicarlo.
