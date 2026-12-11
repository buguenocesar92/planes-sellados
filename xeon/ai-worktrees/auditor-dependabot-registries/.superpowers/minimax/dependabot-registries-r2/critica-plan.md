Revisé el plan contra el código real. Lo principal está bien:

- **Los dos reemplazos en `dependabot.yml` son únicos.** El segundo solo coincide con la entrada `composer`, porque es la única con `day: monday` (`.github/dependabot.yml:8-11`).
- **Los filtros de bats seleccionan lo correcto.** `--filter "registro"` toma los tests 1 y 2, y `--filter "develop"` solo el 3, que pasa a numerarse `ok 1`.
- **Los mensajes que busca el check de "rojo por el motivo correcto" coinciden** con los `sys.exit` de los tests.
- **El commit se hará bien.** El `git add` previo hace falta para que `--only` acepte el archivo nuevo, y `commit-1.txt` no contiene ninguna palabra que rechace la verificación final 7.
- **`ci-github.sh` acepta `--repo/--sha/--intervalo`** (`ci-github.sh:20-38`), y `~/bin/carga-segura` existe con la sintaxis `<nombre> -- <cmd>`.
- **La URL que hoy usa `composer.json` es de muni-graneros** (`composer.json:42-48`, `url` muni-graneros con `no-api: true`). Esa es justamente la URL que el plan espera ver cambiada por el PR #4 antes de abrir este PR.

Objeciones:

1. **La comprobación 4 de «Antes del PR» (línea 231) está fija en la clave `muni-shared` y su texto deja una decisión ambigua.** El comando hace `["repositories"]["muni-shared"]["url"]`. Si el PR #4 renombra la clave, sale con `KeyError` (salida 1), y eso da un `bloqueo.md` que no corresponde. Además, «se usa la del repositorio `vcs` que quede» es una decisión que queda en manos de quien ejecuta, y no revisa los demás repositorios. Composer también acepta `repositories` como lista, y ese caso rompe el comando.
   **Corrección:** reemplazar el `python3` por uno que recorra todos los repositorios, sea dict o lista, y exija que cada `vcs`/`git` cuya URL sea de `github.com` empiece por `https://github.com/Hefesto-spa/`:
   ```
   python3 -I -c 'import sys,json; r=json.load(sys.stdin).get("repositories",{}); r=r.values() if isinstance(r,dict) else r; malas=[x.get("url") for x in r if isinstance(x,dict) and x.get("type") in ("vcs","git") and "github.com" in str(x.get("url","")) and not str(x.get("url","")).startswith("https://github.com/Hefesto-spa/")]; print(*malas, sep="\n"); sys.exit(1 if malas else 0)'
   ```
   Después, borrar la frase «Si la clave `muni-shared` cambió de nombre…». Aplicar lo mismo a la repetición antes de la release (Fuera de alcance, línea 244).

2. **No está definido qué mensaje lleva el commit de una segunda ronda.** El criterio 5 (línea 209) admite «uno por ronda de revisión; nunca `--amend`». Pero el paso 5 solo da `commit-1.txt` y prohíbe editarlo. En una segunda ronda, el constructor tendría que reutilizar ese mensaje (dos commits con el mismo texto que no describen la corrección) o inventar uno.
   **Corrección:** añadir al paso 5: «En rondas posteriores, el commit usa `-F .superpowers/minimax/dependabot-registries-r2/commit-<ronda>.txt`, que deja el coordinador. Si ese archivo no existe, `bloqueo.md` y PARA».

3. **`open(sys.argv[1])` en los tres tests de bats (líneas 91, 106 y 120) no fija la codificación,** y `dependabot.yml` ya trae caracteres no ASCII (el `→` de la línea 2). Hoy no falla: en el locale C, Python 3.7 o superior pasa a UTF-8. Pero en un entorno con locale no UTF-8 que no sea C, el test caería con `UnicodeDecodeError`, y el check de motivo correcto lo reportaría como un rojo que no es.
   **Corrección:** usar `open(sys.argv[1], encoding="utf-8")` en los tres tests y en las verificaciones de las líneas 194 y 216.

No encontré otros riesgos de seguridad. El valor del secreto nunca aparece, el plan solo usa la referencia literal `${{secrets.HEFESTO_READ_TOKEN}}`, y para la comprobación de `admin:org` no amplía el token: la manda a la web.

CRITICA: OBJECIONES
