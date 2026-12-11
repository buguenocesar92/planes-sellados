# gitleaks: la allowlist por ruta eximia el archivo entero

- **Repo:** `/home/cesar/Dev/ai-worktrees/cierre-scaffold-141`
- **Rama:** `cierre-prueba-141`
- **HEAD:** `55b0fbc306e1871111bdbe3f592f4159ba1bdfa5` — commit local, sin push, sin PR y sin merge.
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

```toml
# Configuración del escáner de secretos.
#
# Parte de las reglas por defecto de gitleaks y solo agrega excepciones para
# lo que NO es una credencial. NO hay excepciones por ruta: el escáner mira
# todos los archivos, incluidas las plantillas .env.example, la documentación
# y las pruebas. Lo único que se perdona son valores de ejemplo concretos,
# identificados por su valor y no por el archivo donde están: si aparece un
# valor distinto en ese mismo archivo, el escáner lo sigue detectando.
#
# La lista se declara en forma de mapa [allowlist] porque es la única que leen
# todas las versiones: gitleaks 8.18.x ignora en silencio la forma de array
# [[allowlists]] y 8.19+ rechaza de plano una configuración que trae las dos.
[extend]
useDefault = true

[allowlist]
description = "Valores de ejemplo de la documentación y de las pruebas"
regexTarget = "match"
regexes = [
  # laravel-best-practices/rules/config.md muestra a propósito un .env
  # comprometido (STRIPE_SECRET=… y AWS_SECRET_ACCESS_KEY=…) para explicar por
  # qué no hay que hacerlo. Son los valores del manual, no credenciales.
  '''sk_live_abc123''',
  '''wJalrXUtnFEMI''',
  # Fixture del test de escalada de roles: contraseña inventada.
  '''una-contrasena-larga-42''',
]
```

Los tres valores de ejemplo que quedan se perdonan por valor y no por archivo: `sk_live_abc123` y `wJalrXUtnFEMI` son los valores del manual que `laravel-best-practices/rules/config.md` muestra a proposito para explicar por que no hay que versionar un `.env` comprometido, y `una-contrasena-larga-42` es la contrasena inventada del fixture del test de escalada de roles. Nada se exime por ruta: el escaner sigue mirando las skills, `docs/`, `tests/` y las plantillas `.env.example`. El `.gitleaksignore` (silenciadores por huella exacta) se mantiene intacto.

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
$ /home/cesar/.local/bin/gitleaks dir . --no-banner --redact --config .gitleaks.toml   → salida 0 (0 = sin hallazgos)

# historial
$ /home/cesar/.local/bin/gitleaks git . --log-opts=HEAD --no-banner --redact --config .gitleaks.toml   → salida 0 (0 = sin hallazgos)
```

Con los ejemplos legitimos del repo (plantillas `.env.example`, documentacion
y fixtures de prueba) no hay falsos positivos: 0 hallazgos en ambos.
