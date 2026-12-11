# Guard de destino TLS canonico — kit hefesto-academia-moodle-supabase

- Repo: `hefesto-academia-moodle-supabase`
- Worktree: `/home/cesar/ai-worktrees/tls-academia-moodle-supabase-8dic`
- Rama: `feature/minimax-tls-destino-8dic`
- HEAD: `df34fd8` (local, sin push; nada de PR ni merge)
- Guard comun aplicado: `scripts/tls_destino.sh` u `ops/tls_destino.sh`, sha256
  `521d724c02020d8f`... (identico byte a byte en todos los kits tocados; el canonico
  definitivo lo esta escribiendo el carril `a10db9a64cdfaada4` y se aplicara
  con su sha cuando se entregue: este fichero es la version ya aplicada).

## Scripts tocados

- `scripts/tls_destino.sh`
- `scripts/preflight.php`
- `scripts/coolify-check.sh`
- `docker/config.php`
- `tests/tls_destino.bats`

## Criterio nuevo

- Destino **local** (loopback o un nombre de servicio del compose DECLARADO en
  `HEFESTO_DB_LOCALES`): se admiten los modos sin verificar.
- Destino **no local** (un FQDN, una IP o un nombre de una sola etiqueta que
  no este declarado): solo `sslmode=verify-full` con la CA dedicada de ese
  PostgreSQL (un PEM con el certificado; no vale el bundle generico del
  sistema ni un fichero con montones de certificados).
- `disable`, `allow`, `prefer`, `require` y **`verify-ca`** quedan solo para
  loopback o para el nombre de servicio declarado. `verify-ca` no se admite
  nunca: comprueba la cadena pero no que el nombre del host coincida con el
  certificado, asi que para un destino remoto es tan inseguro como `disable`.
- El destino local **se declara**: no se deduce de que el nombre no tenga
  punto. Un host de una sola etiqueta (`atacante`) es remoto.

## Test que lo fija

`tests/tls_destino.bats` (21 pruebas): el guard rechaza el destino remoto
con `disable`/`prefer`/`require`/`verify-ca`, admite `verify-full` con CA
dedicada y la rechaza sin CA o con bundle generico; y el script por kit
rechaza un host de una sola etiqueta no declarado y deja pasar el declarado
(la excepcion es el loopback).

## Resultado del ensayo

El respaldo sale bien; la restauracion falla por un defecto de scripts/restore_db.py (mismo fallo con el arbol sin este cambio: "must be owner of schema public"), ajeno al criterio de TLS.

## Escáneres

`red-team-fuzzer .` 0, `universal-pattern-detector --with-semgrep .` 0 y
`gitleaks` 0 sobre el worktree.

## Estado final (9-dic, canonico 3386a9b)

- HEAD: `73c84ac`
- sha en el COMMIT: `scripts/tls_destino.sh` c075b94caede7efa994874efafef9d2240e0c6d0a855167c713f4cfbb67cc65d
  · `scripts/estado-coolify.sh` 46dbfa082e985e67edb41efddcdb24b1658690af623b1fd6245137e0e62781e6
  · `scripts/verificar_base_de_datos.sh` 64e11e5d13124a17fa0d8806ebb7209930077b3d2b8da85c81a21ea943a3e4a6
  (los tres byte a byte y versionados; el guard tambien en ops/, copia identica, para los prefloights que lo montan).
- El comprobador del kit llama al verificador por subproceso (VERIFICADOR_BASE): una sola fuente. Los montajes se
  comprueban sobre la PLANTILLA (bloque violaciones_montajes del canonico).
- **NO ADMISIBLE**: su comprobador exige el contrato antiguo (DB_SSLMODE=disable en el render) y su compose declara el modo literal verify-full. Falla cerrado (codigo != 0, sin mensaje de exito). Pendiente del cambio de contrato del carril del canonico.
- Preflight (mitad de runtime): modo TLS DECLARADO (sin el, aborta) · PGHOSTADDR como host efectivo con PGHOST como
  nombre del certificado · rechazo POR VARIABLE de los overrides con las fronteras de su formato (conninfo: espacios;
  URI: ?, & y ,) · CA saneada con frescura (se borra antes: si el guard no la reescribe, no vale).
- Puerta probada de dos formas (tests/puerta_rota.py + tests/stubs/verificador_falla.sh): verificador que falla y
  verificador inejecutable -> el checker sale con codigo != 0 y sin mensaje de exito.
- PENDIENTE: ensayos sin volver a pasar con este canonico (resultado por confirmar) y declaracion literal del destino
  en los composes no admisibles (academia, actas, chatwoot, inventario) + suite con casos en rojo en 6 kits.
