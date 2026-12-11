# hefesto-transferencias-gokapi-sqlite: el manifiesto del respaldo no estaba autenticado

## 1. Que era el hallazgo

En `scripts/respaldo_contrato.py` el manifiesto (`manifest.json`) y el
`SHA256SUMS` viven **dentro** del directorio de respaldo, que es escribible
por quien tenga acceso al volumen. La verificacion comparaba los sha256 de
los artefactos contra los digest que declara el propio respaldo: eso
demuestra que los archivos casan con lo que el respaldo dice, **no que nadie
los haya cambiado**. Quien puede escribir en el volumen cambia los
artefactos y sus digest en la misma operacion. El cifrado `age` tampoco
resuelve nada: el receptor descifra lo que le entregado.

## 2. Que se hizo

1. **Firma Ed25519 de una envoltura canonica** (`scripts/respaldo_firma.py`):
   la envoltura lleva la identidad del kit (`software`, `version`,
   `database`), el **estado de completitud**, los **nombres de los
   artefactos** y el **sha256 de cada uno** (el payload cifrado con `age`
   incluido). El estado va **dentro** de la envoltura firmada.
2. **La firma se guarda aparte**: la envoltura firmada va a un almacen de
   solo escritura (`RESPALDO_FIRMA_DIR`), **fuera** del directorio de
   respaldo, que es escribible. El script se niega a usar un almacen
   dentro del directorio de respaldo.
3. **La clave publica esta fijada** en `certs/respaldo-firma.pub`; la
   **privada vive offline**, fuera del repo y fuera del almacenamiento de
   respaldo (es OTRA que la de cifrado `age`). No se genera ni se versiona:
   el operador la genera una vez y publica solo la publica.
4. **La verificacion va ANTES de aceptar o restaurar**: `ejecutar_check`
   verifica la firma con la clave publica fijada y, si no valida, **no se
   restaura nada**: sale con codigo **6**, nunca se degrada a un aviso. En
   los `restore.py` que descifran con `age`, `ejecutar_check` ya corria antes
   de `descifrar_con_age`, asi que una firma invalida **no descifra nada**.
5. **CLI de firma offline** (`scripts/respaldo_firma_cli.py`): el operador
   firma la envoltura de un manifiesto y deja el resultado en el almacen.

6. **El destino ya no se abre siguiendo enlaces** (segunda tanda, la mismo
   clase de fallo): la jerarquia se creaba con `mkdir(parents=True)` de
   golpe y el archivo con `O_NOFOLLOW`; eso protege el ARCHIVO, no el
   DIRECTORIO. Con un enlace simbolico en el destino o en cualquier
   componente intermedio, la escritura se salia del directorio previsto.
   Ahora `directorio_seguro()` crea la jerarquia **componente a
   componente** bajo una base de confianza (cada padre con
   `O_DIRECTORY|O_NOFOLLOW`, el siguiente con `dir_fd`), comprueba que el
   destino resuelto queda **dentro** de la base y, si no, error. `auditar()`
   deja de hacer `mkdir(parents=True)` a pelo y escribe el registro con
   `dir_fd`. `extraer_tar_seguro()` valida el tar entero antes de escribir
   el primer byte, crea la raiz sin seguir enlaces y escribe cada miembro
   con descriptor de directorio.

No se toco la escritura sin enlaces (`O_EXCL|O_NOFOLLOW`) ni la validacion
de miembros de tar que puso el carril anterior, ni la puerta de destino
vacio del carril `a8d3f0b211694c573`.

> Bloque de endurecimiento propagado byte a byte a las 30 copias, sha256
> `7768e130f3d5257b3291ebc19acf86959fd74db3bff4e7c17c3d704269382314`.
## 3. Copias tocadas

### /home/cesar/Dev/personal/mvp/hefesto-transferencias-gokapi-sqlite

Rama `plan/w3-transferencias-gokapi-sqlite-2026-10-20` · HEAD `8baed8c`

| Fichero | sha256 | lineas |
|---|---|---|
| `scripts/respaldo_contrato.py` | dee5f4df34d9fc8a10d8b88d4d71989251ad51e36b0fd01776d758e078934f7d | 538 |
| `scripts/respaldo_firma.py` | a6a838ab1e29b035b202e31ad2c2decfecfe6425ed2c5d7f24e223202694bae6 | 336 |
| `scripts/respaldo_firma_cli.py` | ee8e40b368187d59af729bfa9cab43796dfbfc70a36a585278dc19d704107240 | 109 |
| `certs/respaldo-firma.pub` | 188510090ec84a01c8d747496f623e46f35efc76ca2acaff29ca5def004d86c0 | 35 |
| `tests/ayudante.bash` | 31162a2ed156743fc682ae9f875ac96155fd193a189973e8ba3a4bf90b947aff | 155 |
| `tests/backup_restore.bats` | 33fa64c7a0c841e89a877bcb6d844901efb9a25f00305ddadfd52132511e2777 | 274 |
| `docs/CONTRATO-RESPALDO.md` | 44fe9a64b05b8a03104ff4f1caa0d1f536096cd3fffa488acc0c24700bda983a | 170 |

### /home/cesar/Dev/ai-worktrees/hefesto-transferencias-gokapi-sqlite-integracion-5dic

Rama `feature/integracion-catalogo-5dic` · HEAD `ece4513`

| Fichero | sha256 | lineas |
|---|---|---|
| `scripts/respaldo_contrato.py` | dee5f4df34d9fc8a10d8b88d4d71989251ad51e36b0fd01776d758e078934f7d | 538 |
| `scripts/respaldo_firma.py` | a6a838ab1e29b035b202e31ad2c2decfecfe6425ed2c5d7f24e223202694bae6 | 336 |
| `scripts/respaldo_firma_cli.py` | ee8e40b368187d59af729bfa9cab43796dfbfc70a36a585278dc19d704107240 | 109 |
| `certs/respaldo-firma.pub` | 188510090ec84a01c8d747496f623e46f35efc76ca2acaff29ca5def004d86c0 | 35 |
| `tests/ayudante.bash` | 31162a2ed156743fc682ae9f875ac96155fd193a189973e8ba3a4bf90b947aff | 155 |
| `tests/backup_restore.bats` | 33fa64c7a0c841e89a877bcb6d844901efb9a25f00305ddadfd52132511e2777 | 274 |
| `docs/CONTRATO-RESPALDO.md` | 44fe9a64b05b8a03104ff4f1caa0d1f536096cd3fffa488acc0c24700bda983a | 170 |

## 4. Los casos del test (los cuatro del encargo, mas los dos de la ampliacion)

| Caso | Que hace | Codigo | Verde |
|---|---|---|---|
| manifiesto **sin firma** | se borra la envoltura firmada del almacen de solo escritura | **6** (firma ausente) | si |
| **firma alterada** | se cambia un caracter de la firma guardada | **6** (no valida) | si |
| **firma de otra clave** | se re-firma la envoltura con otro par de claves | **6** (no valida con la clave publica fijada) | si |
| **artefacto alterado** | se altera un byte del primer artefacto del manifiesto | **2** (checksum) | si |
| camino bueno | el respaldo firmado se verifica (y se restaura) | **0** | si |
| **la firma se verifica antes de descifrar** | se comprueba el orden en el codigo: `ejecutar_check` (que incluye la firma) va antes de `descifrar_con_age` | **0** | si |

La clave de prueba la genera el propio test en runtime
(`openssl genpkey -algorithm ed25519`), vive en el directorio temporal de
bats y **nunca en el repo**: la publica se instala en la clave fijada
(`certs/respaldo-firma.pub` o el override `RESPALDO_FIRMA_CLAVE_PUBLICA`) y la
privada se queda en `$BATS_TEST_TMPDIR`.

## 5. Los casos del endurecimiento de directorios (segunda tanda)

| Caso | Que hace | Verde |
|---|---|---|
| destino que es un **enlace simbolico** | el destino apunta a otro sitio | **rechazado** y **nada escrito fuera** (se mira la ruta de fuera, no solo el codigo) |
| **padre intermedio** que es un enlace simbolico | la jerarquia pasa por un enlace | **rechazado** y nada escrito fuera |
| camino **legitimo** | se crea la jerarquia bajo la base | **verde** |
| **extraccion** con destino que es un enlace | el tar no se extrae ahi | **rechazado** y nada escrito fuera |

Rojo registrado antes de arreglar: los cuatro casos fallaban en el kit piloto
(el modulo no tenia `directorio_seguro` ni `extraer_tar_seguro`), y los 19
anteriores seguian en verde.

## 6. Verificacion

- **Suite bats del kit**: verde (`bats tests/backup_restore.bats`), con los
  casos de la firma dentro. Sin Docker (`## Docker permitido` no venia en el
  encargo), asi que la prueba mas fuerte es la suite con datos sinteticos.
- **`red-team-fuzzer .`**: 0. **`universal-pattern-detector --with-semgrep .`**:
  0 ALTO, 0 MEDIO (4 BAJO preexistentes, ver punto 4 de la seccion 5).
  **`gitleaks detect`**: 0 en el arbol de trabajo.
- Commit local, en español, con el porque. **Sin push, sin PR, sin merge.**
## 7. Lo que queda pendiente

1. **La clave publica fijada no viene en el repo**: `certs/respaldo-firma.pub`
   trae las instrucciones y el operador pega ahi su clave publica Ed25519
   (offline, nunca la privada). Sin ella no se verifica ningun respaldo: es a
   proposito, no hay modo degradado.
2. **El almacen de solo escritura** (`RESPALDO_FIRMA_DIR`) hay que montarlo
   fuera del arbol del repo: el script se niega a usar un almacen dentro del
   directorio de respaldo.
3. **Los respaldos ya existentes no se tocan**: no tienen envoltura firmada y
   `check_backup` los rechaza con codigo 6 hasta que el operador los firme.
3b. **La extraccion de los `scripts/restore.py` de cada kit**: algunos kits
   extraen con su propio codigo (`extractall`, `mkdir(parents=True)`) en vez
   de llamar a `extraer_tar_seguro` del modulo. El helper seguro ya esta en
   el modulo; cambiar el `restore.py` de cada kit es trabajo por kit (los
   ficheros no son identicos entre kits) y queda anotado aqui.
4. **`universal-pattern-detector`**: quedan 4 hallazgos BAJO **preexistentes**
   en `scripts/respaldo_contrato.py` (Clase Diosa, dos listas largas de
   parametros y `opciones_restore` con 11 ramas). Verificados en `HEAD~1`: son
   los mismos 4, sin mi cambio. No los toco porque ese fichero lo esta
   editando el carril `a8d3f0b211694c573` (la puerta de destino vacio) y
   tocarlo a la vez seria pisarlo; 0 ALTO y 0 MEDIO en todos los kits.
5. **`gitleaks`**: en tres kits el escaneo del HISTORIAL marca 4 valores de
   ejemplo en `scripts/coolify-check.sh` (firmas-docuseal) y 1 en
   `.env.supabase.example` (openproject). Son preexistentes (verificado en
   `HEAD~1`) y el arbol de trabajo no tiene ninguno. Ademas el
   `.gitleaks.toml` de los kits declara `[allowlist]` y `[[allowlists]]` a la
   vez: el gitleaks local (8.30.1) rechaza esa mezcla y la CI usa el 8.18.4
   (que si la lee), asi que en local hay que pasar una config compatible.
