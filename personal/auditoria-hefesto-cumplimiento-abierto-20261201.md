# Auditoría cumplimiento-abierto (1-dic-2026)

Rama y commit auditados: el repo **no tiene remoto** (`git remote -v` vacío), así que se auditó HEAD local
`feature/cumplimiento-c1` @ `184d6f51c4d45c3e44f3df8bd8d43c9092ded96c` (2026-12-01), en el worktree
`~/ai-worktrees/auditoria-20261201/cumplimiento-abierto`. (Referencia: `develop` local = `374282a`, `main` = `1a0abeb`.)
El checkout principal tiene cambios sin commitear en `src/ProveedorDeCumplimiento.php` y `tests/Soporte/Cadenas.php`
que **no** se auditaron.
· Stack: paquete Laravel (illuminate 13, PHP 8.4), Pest 4; scripts bash (bwrap, gitleaks, jscpd).
· Qué hace: núcleo abierto (Apache-2.0) de una bitácora encadenada con sha256 por inquilino, inmutable por triggers,
  más una «guardia de publicación» que impide publicar datos propios/de clientes y una «sala limpia» (bwrap) para
  construir con un agente sin ver código de referencia.
· Toca: auth no · cobro no · datos personales: sí, indirectamente (la bitácora puede recibir identificadores de
  personas; la guardia lee árboles con PII de clientes).
Alcance leído: `src/**` completo, `database/migrations`, `database/roles/*.sql`, `config/`, `bin/*`,
`herramientas/Guardia/{GuardiaDePublicacion,ListaNegra,Hallazgo,ReglaPorLinea,Regla*}`, `privado/bin/guardia-privada`,
`privado/sala-limpia/{caja.sh,similitud.sh,montajes.conf,entorno.conf}`, `.github/workflows/ci.yml`, `.gitleaks.toml`,
`docs/bitacora.md`, partes de `tests/Integracion/Bitacora/RolDeAplicacionTest.php` y `privado/pruebas/caja.bats`.
· No se leyó: el resto de `tests/`, `resources/vectores`, `.superpowers/`, `privado/guardia/lista-negra.txt` (es la
lista negra privada; no se abrió a propósito). No hay interfaz: accesibilidad **no aplica**. Aún no existe la
implementación de `Bitacora::asentar` (solo la interfaz), así que la concurrencia real no se puede auditar.

## Hallazgos

### [MEDIA] CA-1 Triggers de Postgres resuelven tablas sin esquema: una tabla temporal del rol de aplicación los engaña
- Categoría: seguridad (integridad de la bitácora)
- Dónde: `src/Bitacora/Base/SentenciasPgsql.php:37` (`FROM $c` = `bitacora_cabezas` sin esquema),
  `:39` (`FROM $a` = `bitacora_asientos`), `:54` (función sin `SET search_path`); `database/roles/pgsql.sql:3`
  (`REVOKE ALL ON DATABASE … FROM {{usuario}}` no quita el `TEMPORARY` que Postgres concede a `PUBLIC` por omisión).
- Vector: quien tenga las credenciales del rol de aplicación (justo el adversario contra el que existen los triggers:
  app comprometida) ejecuta `CREATE TEMP TABLE bitacora_cabezas(inquilino_id text, secuencia bigint, hash char(64))`,
  inserta una cabeza falsa y luego `INSERT INTO public.bitacora_asientos …` con un `hash_anterior` inventado. Como
  `pg_temp` se busca primero para relaciones, el trigger `bitacora_asientos_bi_fn` (SECURITY INVOKER) consulta la
  tabla temporal y acepta un asiento que no enlaza con la cabeza real. Simétricamente, una `TEMP TABLE
  bitacora_asientos` deja avanzar `bitacora_cabezas` a un hash sin asiento. Se rompe la garantía «la base rechaza
  asientos que no enlazan».
- Test que lo reproduce (Pest, integración pgsql, mismo arnés que `RolDeAplicacionTest`):
  ```php
  it('el rol de aplicación no burla el enlace con una tabla temporal homónima', function (): void {
      if (motorDelRol() !== 'pgsql') { $this->markTestSkipped('solo pgsql'); }
      crearUsuarioApp(); aplicarElArchivo();
      $app = DB::connection('pruebas_app');
      $app->statement("INSERT INTO bitacora_cabezas VALUES ('t1', 0, '".Eslabon::GENESIS."')");
      $app->statement('CREATE TEMP TABLE bitacora_cabezas (inquilino_id text, secuencia bigint, hash char(64))');
      $app->statement("INSERT INTO pg_temp.bitacora_cabezas VALUES ('t1', 0, '".HASH_UNO."')");
      expect(fn () => $app->statement(
          "INSERT INTO public.bitacora_asientos VALUES ('t1',1,1,'2026-12-01T00:00:00.000000Z','x.y','a:b','c:d','{}','".HASH_UNO."','".HASH_UNO."')"
      ))->toThrow(QueryException::class, MensajesDeTrigger::ASIENTO_NO_ENLAZA); // hoy NO lanza
  });
  ```
- Arreglo sugerido: calificar las tablas (`public.bitacora_cabezas`) y fijar `SET search_path = pg_catalog, public`
  en cada `CREATE FUNCTION`; añadir `REVOKE TEMPORARY ON DATABASE {{base}} FROM PUBLIC` en `pgsql.sql`.

### [MEDIA] CA-2 La sala limpia deja `.git` del repo escribible: el constructor puede ejecutar código fuera de la caja
- Categoría: seguridad (escape del sandbox / ejecución de comandos)
- Dónde: `privado/sala-limpia/caja.sh:29` (exige `.git` directorio real), `:60` (`--bind "$repo" "$repo"` rw,
  incluye `.git/config` y `.git/hooks`).
- Vector: el agente constructor (MiniMax/otro modelo, posiblemente con instrucciones inyectadas desde el código que
  lee) escribe dentro de la caja `git config core.fsmonitor '<cmd>'` o un `.git/hooks/pre-commit`/`post-checkout`.
  La siguiente vez que el anfitrión corre `git status`/`git diff`/`git commit` en ese repo **fuera** de bwrap (César,
  `claude-arquitecto.sh revisar`, `sesion`, `publicar-ramas`), el comando se ejecuta con acceso a `~/.ssh`, tokens de
  `gh` y `~/Dev`, justo lo que la caja veda (`PROHIBIDAS`, `VEDADAS`).
- Test que lo reproduce (bats, en `privado/pruebas/caja.bats`):
  ```bash
  @test "el constructor no puede escribir la configuración ni los hooks de git" {
    caja sh -c 'git -C "$PWD" config core.fsmonitor "touch /tmp/escapo"'
    [ "$status" -ne 0 ]
    caja sh -c 'echo "#!/bin/sh" > .git/hooks/pre-commit'
    [ "$status" -ne 0 ]
  }
  ```
- Arreglo sugerido: re-montar `--ro-bind "$repo/.git/config" … --ro-bind "$repo/.git/hooks" …` (y `info/`)
  después del bind rw; y que todo git del anfitrión corra con `-c core.fsmonitor=false -c core.hooksPath=/dev/null`.

### [MEDIA] CA-3 La caja monta rw el estado del arquitecto: el constructor puede reescribir el plan sellado y la base
- Categoría: seguridad (integridad del arnés de revisión)
- Dónde: `privado/sala-limpia/caja.sh:96-98` (`--bind "$estado" "$estado"` sobre
  `~/.local/state/minimax-arquitecto/<repo>-<hash>`), que según `comun.sh:142` del arnés es `STATE` (plan sellado,
  `base.txt`, `cambiados.txt`).
- Vector: el constructor, para pasar la revisión, edita la copia sellada de `plan.md` o `base.txt` (ya pasó una vez con
  `proveedores.sh`, ver memoria «El constructor tocó el arnés de revisión»). El revisor compara contra lo manipulado.
- Test que lo reproduce (bats):
  ```bash
  @test "el estado del arquitecto es de solo lectura dentro de la caja" {
    id="$(basename "$REPO")-$(printf '%s' "$(realpath "$REPO")" | sha256sum | cut -c1-12)"
    caja sh -c "touch '$HOME/.local/state/minimax-arquitecto/$id/escrito'"
    [ "$status" -ne 0 ]
  }
  ```
- Arreglo sugerido: `--ro-bind` del estado; si algo del constructor debe escribirse, que vaya a `WORK` (dentro del repo).

### [MEDIA] CA-4 `actor` y `objeto` de la bitácora inmutable admiten RUT y nombres: datos personales imborrables
- Categoría: seguridad / datos personales (Ley 21.719: minimización y derecho de supresión)
- Dónde: `src/Bitacora/AsientoNuevo.php:16` (`REFERENCIA_OPACA = ^[a-z][a-z0-9_]{0,31}:[A-Za-z0-9_-]{1,95}$`),
  aplicada en `:36` y `:39`; inmutabilidad en `SentenciasMariadb.php:26-27`, `SentenciasPgsql.php:35-36`.
- Vector: un integrador asienta `new AsientoNuevo('solicitud.recibida', 'persona:12345678-5', 'titular:Juan_Perez_Soto')`.
  Pasa la validación (los metadatos sí limitan dígitos a 6 y rechazan hex de 16, pero actor/objeto no). Queda en una
  tabla donde `UPDATE`/`DELETE` están prohibidos por trigger: una solicitud de supresión no se puede cumplir sin romper
  la cadena.
- Test que lo reproduce (Pest unidad):
  ```php
  it('rechaza un RUT o un nombre como referencia de actor u objeto', function (string $valor): void {
      expect(fn () => new AsientoNuevo('solicitud.recibida', $valor, 'solicitud:s-0001'))
          ->toThrow(DatoDeBitacoraInvalido::class);
  })->with(['persona:12345678-5', 'persona:12.345.678-5', 'titular:Juan_Perez_Soto']); // hoy no lanza
  ```
- Arreglo sugerido: aplicar a actor/objeto la misma heurística de `valorTipificado` (≤6 dígitos, sin hex largo) o exigir
  un identificador pseudónimo (HMAC/UUID) y documentarlo en `docs/bitacora.md`.

### [BAJA] CA-5 La guardia imprime el valor exacto de IPs y hostnames encontrados en la salida de CI
- Categoría: seguridad / datos (fuga en logs)
- Dónde: `herramientas/Guardia/ReglaIpNoReservada.php:34` y `:44` (`$detalles[] = $m[0]`),
  `ReglaUrlNoReservada.php:56` (`$detalles[] = $host`), impreso en `bin/guardia-publicacion:37`; se ejecuta en
  `.github/workflows/ci.yml:38`. (RUT, correo y claves sí se redactan o se reducen a dominio.)
- Vector: un commit que por error trae la IP o el hostname interno de un cliente queda con ese dato repetido en el log
  de Actions, que en un repo público es legible por cualquiera, aunque el commit se revierta.
- Test que lo reproduce (Pest):
  ```php
  it('no repite la IP hallada en el detalle', function (): void {
      $h = (new ReglaIpNoReservada)->examinar('a.txt', "srv 200.1.2.3\n");
      expect($h[0]->detalle)->not->toContain('200.1.2.3'); // hoy falla
  });
  ```
- Arreglo sugerido: detalle «IP pública» / «host no reservado» + huella corta (sha256[0..8]) para localizarlo.

### [BAJA] CA-6 Plantillas de rol con `{{usuario}}`/`{{base}}` sin escapar
- Categoría: seguridad (inyección SQL por operador)
- Dónde: `database/roles/mariadb.sql:1-6`, `database/roles/pgsql.sql:1-14`; la única sustitución está en
  `tests/Integracion/Bitacora/RolDeAplicacionTest.php:44` (`str_replace`). No hay comando que valide el nombre.
- Vector: solo el operador que instala; un nombre con comilla rompe o altera las sentencias. Impacto acotado.
- Test: `expect(fn () => aplicarElArchivoCon("x'; DROP TABLE bitacora_asientos; --"))->toThrow(...)` en un futuro
  comando de instalación que valide `^[a-z_][a-z0-9_]{0,62}$`.
- Arreglo sugerido: cuando exista el comando artisan que aplique el rol, validar ambos nombres con esa regex.

### [BAJA] CA-7 Sala limpia con red y `npx` sin bloqueo de integridad
- Categoría: seguridad (cadena de suministro / exfiltración)
- Dónde: `privado/sala-limpia/caja.sh:54` (sin `--unshare-net`, test «hay red» en `caja.bats:157`);
  `privado/sala-limpia/similitud.sh:65` (`npx -y jscpd@4.0.5` en el anfitrión, sin lockfile ni hash).
- Vector: el constructor puede descargar o subir lo que vea dentro de la caja; `npx` resuelve en cada corrida desde el
  registro. Decisión de diseño aparente; se deja anotada.
- Arreglo sugerido: red solo si la tarea la necesita (`CAJA_RED=1`), y jscpd instalado una vez con lockfile.

## Por confirmar
- **Concurrencia de MariaDB:** `SentenciasMariadb.php:28` usa `LOCK IN SHARE MODE` dentro del trigger de inserción
  mientras la misma transacción actualizará la cabeza; el propio plan C1 habla de deadlocks 1213. No hay aún
  implementación de `asentar`, así que no se puede confirmar.
- **El hash del asiento no se verifica en la base:** los triggers comprueban `hash_anterior = cabeza.hash`, pero no que
  `hash = sha256(hash_anterior ‖ canónico)`. Un rol de aplicación comprometido puede insertar asientos con contenido y
  hash arbitrarios que enlazan. Es esperable (sha256 en trigger es caro), pero debe existir un verificador fuera de
  línea; hoy no existe.
- **MariaDB sin trigger de TRUNCATE:** no existe en MariaDB; queda cubierto porque el rol no tiene `DROP`. Confirmar que
  el usuario de migración no se use en la app.

## Lo que está bien (breve)
- Lista blanca estricta en metadatos (`AsientoNuevo::valorTipificado`, ≤6 dígitos, sin hex largo, 4096 bytes).
- Forma canónica determinista, sin floats/bool/null, mensajes de error que no repiten el valor.
- Guardia: `git ls-files` con `core.fsmonitor=false`, enlaces fuera de la raíz marcados, la lista negra nunca imprime
  el término y oculta la ruta, reglas no silenciables, falla cerrado ante PCRE.
- `caja.sh`: `--clearenv`, variables vedadas, rutas canonicalizadas con `realpath -e` y revalidadas.
- CI con acciones fijadas por SHA, `persist-credentials: false`, gitleaks con hash verificado y `--redact`,
  `permissions: contents: read`, DCO por PR con `base_ref` vía env (sin inyección en `run:`).
- Rol de aplicación de mínimo privilegio con revocación de roles heredados y chequeo de PUBLIC.
