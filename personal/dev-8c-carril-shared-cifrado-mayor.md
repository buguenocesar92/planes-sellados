# Carril shared-cifrado-mayor (dev-b6 / dev-8c): `shared-cifrado-mayor`

- Repo: buguenocesar92/hefesto-laravel-shared. Worktree `~/ai-worktrees/hefesto-laravel-shared-cifrado-mayor`,
  rama `feature/cifrado-mayor-falla-cerrado` desde `feature/cifrado-falla-cerrado` (8be3557, PR #16).
  Base definitiva: develop después del merge del #16.
- Plan: `.superpowers/minimax/shared-cifrado-mayor/plan.md` (no versionado). Estado: BORRADOR, sin sellar.
- vendor: `composer install` por carga-segura (lanzado; ver estado abajo).

## Decisiones
- Opt-out: SIN interruptor global (decisión del coordinador dev-b6). Opt-out por columna y explícito:
  `'campo' => EncryptedSeguro::TOLERANTE` (= `EncryptedSeguro::class.':tolerante'`, parámetro nativo de cast de
  Laravel). Cada lectura ilegible de esa columna deja `Log::warning` (mensaje fijo `AVISO_TOLERANTE`, contexto
  modelo/atributo/clave) y `CifradoIlegible` con `tolerante: true`. Opción desconocida (tipeo) lanza
  InvalidArgumentException.
- Config `hefesto-shared.cifrado.estricto`: se ELIMINA (archivo, mergeConfigFrom y tag de publicación). Si quedó en un
  sistema, se ignora y el comando de conteo lo avisa; la guía pide borrarla.
- Excepción: `CifradoIlegibleException extends DecryptException`; mensaje
  `No se pudo descifrar <Clase>::$<atributo> (clave <pk|sin clave>). Revisar con hefesto:cifrado:auditar; ver UPGRADING.md.`
  Sin valor, sin ciphertext, sin previous. Rama estricta: evento sí, log no (lo reporta el manejador).
- Versión: 0.4.0 (convención del repo: en 0.x la ruptura va en la minor). 1.0.0 queda a decisión de César.
  Orden: 0.3.0 (con el conteo) publicada antes que 0.4.0.

## Comando de conteo
`hefesto:cifrado:auditar` de la minor NO alcanza tal cual: imprime tabla.columna sin el modelo, no tiene salida
estructurada, sale 1 también por uso inválido, no separa texto plano de cifrado con otra clave y no hay test de solo
lectura. Se completa en la Tarea 2 (salida por modelo y columna, `--json`, códigos 0/1/2, texto_plano/cifrado_ajeno,
aviso de config ignorada, test de cero sentencias de escritura).

## Consumidores Hefesto (conteo FUERA de alcance; producción requiere autorización de César)
hefesto-scaffold (Requerimiento preset + FilamentMapper: todos los sistemas generados con campos `encrypt`),
calify-fit-api, hefesto-cotizador, portafolio-backend; paquetes sin datos propios: hefesto-laravel-arcop-panel,
hefesto-laravel-mfa, hefesto-laravel-ui. calify, cotizador y scaffold tienen `tests/Feature/EncryptedSeguroTest.php`
que fija la lectura en claro de filas heredadas: se rompe al subir (esperado; la guía lo cubre).

## Crítica
- Ronda 1 (gemini,copilot,deepseek con flock): ver abajo.

## Falta para sellar
1. Merge del #16 a develop; rebase/recrear la rama sobre origin/develop y actualizar archivo:línea.
2. Estado del tag 0.3.0 (César) para el encabezado del CHANGELOG.
3. Copiar el anexo, crítica sin objeciones, `sellar`.
