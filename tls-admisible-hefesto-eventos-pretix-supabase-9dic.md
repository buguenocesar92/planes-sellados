# Destino TLS: hefesto-eventos-pretix-supabase (canonico final 3386a9b, 9-dic)

- Worktree: `/home/cesar/ai-worktrees/tls-eventos-pretix-supabase-8dic` · rama `feature/minimax-tls-destino-8dic` · commit `109c611`
- **Veredicto: ADMISIBLE** (el verificador canonico sale con **0** sobre la plantilla
  del compose de este kit).

## Canonico aplicado byte a byte (sha verificado EN EL COMMIT)

| Fichero | sha256 |
|---|---|
| `scripts/tls_destino.sh` | `c075b94caede7efa994874efafef9d2240e0c6d0a855167c713f4cfbb67cc65d` |
| `scripts/estado-coolify.sh` | `46dbfa082e985e67edb41efddcdb24b1658690af623b1fd6245137e0e62781e6` |
| `scripts/verificar_base_de_datos.sh` | `64e11e5d13124a17fa0d8806ebb7209930077b3d2b8da85c81a21ea943a3e4a6` |
| `scripts/coolify-check.sh` (este kit) | `c599acf4ac43624a8daa98e2e2d1eeb0c6d51d0b90b91968d473d56001e2386a` |

`scripts/coolify-check.sh` **llama al verificador por subproceso** (una sola fuente, sin
bloque embebido) y su puerta mira el **codigo de salida**: "no se pudo ejecutar" (126/127)
no es lo mismo que "el destino no cumple la politica". Lleva el bloque canonico de
`violaciones_montajes` (resuelve las fuentes de verdad). `tests/puerta_rota.py` y
`tests/stubs/verificador_falla.sh` quedan versionados.

## Que declara el compose

```
      PGHOST: ${DB_HOST:?Configurar DB_HOST}
      PGPORT: '5432'
      PGSSLMODE: verify-full
      PGSSLROOTCERT: /certs/ca.crt
      TLS_DESTINO_SERVICIOS: "${DB_DESTINO_SERVICIOS:-app,dbtools,filetools,migrate,periodic,preflight}"
      PGHOST: ${DB_HOST:?Configurar DB_HOST}
      PGPORT: '5432'
      PGSSLMODE: verify-full
      PGSSLROOTCERT: /certs/ca.crt
      TLS_DESTINO_SERVICIOS: "${DB_DESTINO_SERVICIOS:-app,dbtools,filetools,migrate,periodic,preflight}"
```

## Casos comprobados por codigo de salida

| Caso | Salida |
|---|---|
| Legitimo: la base es el servicio `db` del compose | **0** |
| No admisible: destino remoto con `sslmode=disable` | **1** (sin mensaje de exito) |
| Conninfo que declara el host (`host = 10.0.0.1`) | **1** (rechazada) |
| El compose de este kit (`compose.yaml`) | **0** |

Los tres casos y los **cuatro tests de runtime** (conninfo con `host = <IP>`, conninfo con
`,hostaddr=<IP>`, `PGHOSTADDR` mandando sobre `PGHOST`) y el **test de puerta** que rompe la
fuente unica estan en `tests/tls_destino.bats`.

## Suite

`bats tests/` completo: **126 ok / 3 fallos**. `bats tests/tls_destino.bats`: en verde.

## Ensayo

Ensayo de respaldo/restauracion del kit (ENSAYO OK en la ronda anterior).

**No se ha re-ejecutado en esta ronda**: este carril no tiene Docker permitido. El ensayo
sigue en verde segun la ronda anterior.

## La puerta (comprobado, no supuesto)

Con el verificador de la fuente unica roto a proposito (`tests/puerta_rota.py` +
`tests/stubs/verificador_falla.sh`), el comprobador de este kit **sale con codigo distinto de
cero** y **no imprime ningun mensaje de exito**: el destino se mira ANTES de anunciar que el
contrato se cumple.

## Pendiente

- **Casos en rojo (suite completa)**: 3 casos de `tests/coolify-estado.bats`: el canonico exige el PID del listener (`COOLIFY_SSH_PID`) para demostrar que el socket es un tunel SSH, y el mensaje de rechazo es otro. El caso necesita un proceso SSH real, no un listener simulado: lo hereda el carril del canonico (que es el duenno de `scripts/estado-coolify.sh`).

- **CA dedicada**: `certs/ca.crt` (raiz CA del PostgreSQL de Supabase) no esta en el repo
  (`certs/*.crt` en `.gitignore`): la aporta el operador desde el panel del proyecto. Sin
  ella el preflight aborta (`Falta certificado CA`), que es lo que debe pasar.
- El canonico puede volver a cambiar de sha: hay que reaplicar byte a byte y repetir las
  suites y los ensayos.
- Nada de push, PR ni merge.
