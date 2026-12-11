# Cierre — `hefesto-scaffold` · `v6-core-chile`

- **Carril:** L1 de la oleada 1 del núcleo políglota V6.
- **Repo:** `hefesto-scaffold` (KraftDo/Hefesto). Rama `feature/minimax-v6-core-chile`, base `0169748`.
- **Estado:** APROBADO (Codex, provisional → confirmado por Gemini). Sin push ni merge: el plan los deja fuera de alcance.

## Qué quedó

Workspace Rust `core-rs/` con el crate `hefesto-chile` (0.1.0): `rut` (paridad exacta con
`RutHelper` de PHP), `iva` (desglose en pesos enteros, sin coma flotante), `indices` (UF/UTM a
pesos, el valor entra como parámetro) y `dte` (tipos de documento y cuadratura de totales).
`Cargo.lock` commiteado, `rust-toolchain.toml` fija 1.100.0 con clippy y rustfmt.

Las tres exclusiones del generador (`/core-rs`, `/gateway-go`, `/data-py`) dejan el núcleo fuera
del árbol base: es fuente del scaffold, no material del proyecto generado.

CI: `.github/workflows/core-rs.yml`. Toolchain por el `rustup` del runner (lee
`core-rs/rust-toolchain.toml`); si no está, el job falla con mensaje claro y no descarga nada.

## Verificación

`verificacion.txt` del slug: 30 entradas, todos los verdes en `exit=0`, con los cinco rojos de TDD
fallando como debían. Cierre: PHPStan `[OK] No errors`; `tests/Generador/Nucleo` 252 passed /
6 skipped; Pint en verde; `check-workflow-policy.sh` «Política de workflows OK»;
`red-team-fuzzer` 0 ALTO / 0 MEDIO; `universal-pattern-detector --with-semgrep` 0 ALTO / 0 MEDIO /
1 BAJO.

## Desvíos

- Contenedor de base de datos: en esta máquina los contenedores vivos son
  `scaffold-laravel-filament-pwa-app-*` y el compose del worktree dice `hefesto-scaffold-app-*`.
  Las corridas de Pest llevan `TEST_AISLADO_DB` / `TEST_AISLADO_IMAGEN` (variables que el propio
  `tools/dev/test-aislado.sh` soporta). Sólo entorno.
- `tools/dev/test-aislado.sh … --pint` no puede correr desde un worktree (el contenedor no ve
  `.git`). La verificación de cierre usa `./vendor/bin/pint --test` en el host.
- `rut::format` con cuerpo no numérico devuelve el RUT limpio; el `RutHelper` de PHP trunca en
  silencio. Se sigue el contrato del plan (que fija el vector de test) y queda anotado.

## Pendiente para otros carriles

Bindings WASM y FFI a PHP (L6), `hefesto-crypto` (L2), `hefesto-crdt`, preset opcional con
`--with-rust-wasm` (L5). `RutHelper` de PHP sigue siendo la implementación que usa Laravel hasta
que exista el puente FFI.

## Nota

`universal-pattern-detector` marca BAJO `Exclusiones::delArbolBase` por método extenso (86 líneas).
Es una tabla de pares, no tres variantes de un comportamiento: el plan dice que no amerita patrón
y no se tocó.
