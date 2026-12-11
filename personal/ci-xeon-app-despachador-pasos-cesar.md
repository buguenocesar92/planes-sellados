# GitHub App del despachador del CI (cuenta muni-graneros): pasos para César

Fecha: 2026-11-30. Repo: `buguenocesar92/ci-xeon`, rama `feature/despachador-cuota-propia`.


## Versión corta (detalle más abajo)

1. En github.com con la cuenta **muni-graneros**: Settings → Developer settings → GitHub Apps → New GitHub App.
2. Nombre `muni-graneros-ci-xeon-despachador`, Homepage `https://github.com/muni-graneros`, **Webhook desmarcado**.
3. Permisos de repositorio: **Actions: Read-only**, **Administration: Read and write**, **Metadata: Read-only**. Nada más.
   Instalable «Only on this account». → Create GitHub App.
4. En la App: anota el **Client ID** y en «Private keys» → **Generate a private key** (se descarga un `.pem`).
5. En el Xeon:
   `install -d -m 700 ~/.config/gh-app-despachador/muni-graneros`
   `install -m 600 ~/Descargas/<archivo>.pem ~/.config/gh-app-despachador/muni-graneros/clave.pem`
   `install -m 600 /dev/null ~/.config/gh-app-despachador/muni-graneros/client-id && nano ~/.config/gh-app-despachador/muni-graneros/client-id` (pega el Client ID)
   `shred -u ~/Descargas/<archivo>.pem`
6. En la App: Install App → muni-graneros → **Only select repositories** → los 31 repos de `CI_REPOS` (lista en §3).
7. Prueba (no imprime el token): el comando de §4. Debe decir «token de la App: vence …».
8. Avísame. Yo fusiono y despliego la rama; luego `journalctl --user -u ci-xeon-despachador | grep api-vuelta` debe decir `token=app`.

No pegues la clave ni el Client ID en el chat.

## Para qué

El despachador municipal gasta las 5.000 llamadas por hora de la cuenta `muni-graneros`, que comparte con unas 28
sesiones que usan `gh`. El 30-nov se congeló con 179 llamadas restantes. Con una GitHub App instalada en la cuenta, el
despachador usa un token propio con cuota aparte (5.000/h como mínimo, sólo para él).

Mientras la App no exista, o si falla, el despachador sigue con el token de la cuenta y lo avisa en el journal. Crear
la App no rompe nada y no cambia nada hasta que la rama esté fusionada y desplegada.

## Antes de empezar

- `muni-graneros` es una **cuenta de usuario**, no una organización. La App se crea en la configuración personal de
  esa cuenta y sólo se puede instalar en ella. No existe el permiso «Self-hosted runners» de organización: en una
  cuenta de usuario los runners de un repo dependen del permiso **Administration** del repositorio.
- Es una App **distinta** de la de Composer (`muni-graneros-composer-ci`, PR #25 de `scripts`). No reutilices esa App ni
  su clave: la de Composer se copia a los secretos de los repos, y esta lleva un permiso de escritura que ningún
  workflow debe poder usar.
- No pegues la clave, el App ID ni el Client ID en ningún chat. Todo va por archivo.

## 1. Crear la App

Con la sesión de **muni-graneros** en github.com:

1. Foto de perfil → **Settings** → **Developer settings** → **GitHub Apps** → **New GitHub App**.
2. **GitHub App name:** `muni-graneros-ci-xeon-despachador` (tiene que ser único en GitHub; si está tomado, agrega un
   sufijo).
3. **Homepage URL:** `https://github.com/muni-graneros`.
4. **Callback URL:** vacío. Sin «Request user authorization (OAuth) during installation», sin «Enable Device Flow».
5. **Webhook:** desmarca **Active**. Sin URL y sin secreto: la App no recibe eventos.
6. **Repository permissions** (sólo estos tres; todo lo demás en «No access»):

   | Permiso | Nivel | Para qué lo usa el despachador |
   |---|---|---|
   | **Actions** | Read-only | listar los runs y los jobs en cola y en curso |
   | **Administration** | Read and write | listar los runners propios del repo, pedir el runner JIT de cada VM y dar de baja los runners |
   | **Metadata** | Read-only | comprobar que el repo es privado (GitHub lo marca solo) |

   **Organization permissions** y **Account permissions:** ninguno.
7. **Where can this GitHub App be installed?** → **Only on this account**.
8. **Create GitHub App**.

Verificado contra la documentación de GitHub («Permissions required for GitHub Apps») y contra el código
(`despachador.sh`): `generate-jitconfig` y el borrado de un runner piden Administration: write; listar runners,
Administration: read; runs y jobs, Actions: read.

## 2. Clave y Client ID

En la página de la App recién creada:

1. Anota el **Client ID** (empieza con `Iv`). No es secreto, pero tampoco lo pegues en el chat.
2. **Private keys** → **Generate a private key**. Se descarga un `.pem`: es la credencial de larga duración.

En el Xeon, con tu usuario (`cesar`, el mismo que corre el despachador):

```bash
# 1) directorios, sólo para tu usuario
install -d -m 700 ~/.config/gh-app-despachador ~/.config/gh-app-despachador/muni-graneros

# 2) la clave descargada (ajusta la ruta del .pem)
install -m 600 ~/Descargas/<archivo>.private-key.pem ~/.config/gh-app-despachador/muni-graneros/clave.pem

# 3) el Client ID, una línea (lo escribes con el editor, no por argumento)
install -m 600 /dev/null ~/.config/gh-app-despachador/muni-graneros/client-id
${EDITOR:-nano} ~/.config/gh-app-despachador/muni-graneros/client-id

# 4) borrar la descarga
shred -u ~/Descargas/<archivo>.private-key.pem
```

Tienen que quedar así: directorios `700`, archivos `600`, tuyos, y **sin enlaces simbólicos**. Con otra cosa el
despachador rechaza la App y sigue con el token de la cuenta.

No guardes otra copia de la clave. Si se pierde, se genera otra.

## 3. Instalar la App en los repos del CI

En la página de la App: **Install App** → `muni-graneros` → **Only select repositories** → los repos de `CI_REPOS`.

La lista vigente la imprime este comando (no gasta cuota de la API):

```bash
bash -c 'source ~/Dev/scripts/ci-xeon/config.sh; tr " " "\n" <<<"$CI_REPOS"'
```

Al 30-nov son estos 31:

```
rrhh-graneros                 ferias-api-graneros           venta-puestos
plataforma-graneros           control-acceso-graneros       seguridad-graneros
inventario-graneros           credenciales-graneros         dispositivos-graneros
discapacidad-graneros         licencias-graneros            feria-graneros
cas-graneros                  scaffold-laravel-filament-pwa dahua-reports
dahua-bridge                  laravel-rag                   laravel-centinela
laravel-panel-base            atencionvecino                paginaweb-graneros
network_discovery             laravel-muni-onboarding       laravel-muni-acceso
laravel-muni-mfa              demo-engine                   laravel-anonimizacion
laravel-arcop-panel           laravel-muni-candados         laravel-muni-shared
laravel-muni-ui
```

No elijas «All repositories»: la App lleva escritura de administración, y sólo debe alcanzar lo que el CI sirve.
Cuando se agregue un repo a `CI_REPOS`, hay que agregarlo también aquí (Settings → Applications → Installed GitHub
Apps → Configure). Un repo de `CI_REPOS` que falte en la instalación no se sirve: el journal lo dice como «no se pudo
verificar la visibilidad».

## 4. Probar

El comando pide un token a la App y muestra sólo cuándo vence. El token no se imprime.

```bash
~/ai-worktrees/ci-xeon-despachador-cuota-propia/app-token.sh muni-graneros \
  | { read -r _; read -r vence; echo "token de la App: vence $(date -d "@$vence" '+%F %T')"; }
```

(Cuando la rama esté fusionada y desplegada, el mismo script queda en `~/Dev/scripts/ci-xeon/app-token.sh`.)

Qué significa cada error:

| Mensaje | Qué está mal |
|---|---|
| `permisos inseguros` / `no puede ser un enlace simbólico` / `no existe` | el directorio o los archivos del paso 2 no están como se pide |
| `client-id inválido` | el archivo `client-id` no tiene el Client ID en una sola línea |
| `clave privada inválida` | el `.pem` está dañado o no es la clave de la App |
| `sin instalación de la App en muni-graneros (HTTP 404)` | falta el paso 3, o la clave es de otra App |
| `la instalación es de otra cuenta` | la App se instaló en otra cuenta: nunca mezclar entidades |
| `no pude crear el token (HTTP 422)` | a la App le falta alguno de los tres permisos del paso 1 |
| `el token trae permisos distintos de los pedidos` | GitHub devolvió otros permisos; revisa el paso 1 y vuelve a instalar |

Ese token de prueba queda vivo hasta una hora y no se usa para nada más.

## 5. Después de fusionar y desplegar

No hay nada que configurar: el despachador municipal detecta el directorio del paso 2 en la vuelta siguiente al
reinicio del servicio. Para confirmarlo:

```bash
journalctl --user -u ci-xeon-despachador --since '-10 min' | grep 'api-vuelta'
```

Cada vuelta deja una línea como
`api-vuelta: gastan=12 sin_costo=58 (200=9 304=58 error=0 otras=3) token=app hora=310`.
`token=app` confirma que usa la App; `token=cuenta` con un `AVISO … GitHub App` antes dice por qué no.

## Riesgos que conviene tener presentes

- **Administration: write es un permiso amplio** (ajustes del repo, colaboradores, borrado). GitHub no ofrece uno más
  fino para los runners de un repo en una cuenta de usuario. Hoy el despachador ya trabaja con el token completo de la
  cuenta, así que la App reduce el alcance (sólo esos repos, sólo tres permisos, tokens de una hora), pero la clave
  `.pem` es una credencial de larga duración: quien la lea puede emitir tokens hasta que se rote.
- **Rotación:** generar una clave nueva en la App, reemplazar `clave.pem` (600), probar con el paso 4 y recién
  entonces borrar la clave vieja en «Private keys».
- **Emergencia (clave filtrada):** en la instalación de la App, **Suspend**. Corta los tokens al momento; el
  despachador avisa en el journal y sigue con el token de la cuenta.
- **Instancia personal (`buguenocesar92`):** no cambia con esto. Tendrá su propia App, en
  `~/.config/gh-app-despachador/buguenocesar92/`, cuando se coordine con dev-45. Nunca la misma App ni la misma clave:
  el código lo comprueba y se rehúsa.
