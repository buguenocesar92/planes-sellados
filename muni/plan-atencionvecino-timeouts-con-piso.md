# Plan

Que ninguna variable de entorno vacía, booleana o con texto deje en 0 un timeout HTTP o un tope de `atencionvecino`
(mismo defecto que se corrigió hoy en licencias, feria y los topes de paginaweb/discapacidad/dispositivos/rrhh).
`(int) env()` convierte `''`, `'true'` o `'abc'` en 0: `Http::timeout(0)` espera sin límite, un tope en 0 bloquea o
deja pasar todo.

## Diagnóstico (origin/develop)

| config | clave | variable | dónde se usa |
|---|---|---|---|
| `config/services.php:57` | `services.mensajeria.timeout` | `MENSAJERIA_TIMEOUT` | app/Services/Whatsapp/ApiWhatsappGateway.php:19 |
| `config/services.php:67` | `services.personas_api.timeout` | `PERSONAS_API_TIMEOUT` | app/Accesos/EnviarAccesoAlRegistro.php:97, app/Accesos/EnviarLoteDeAccesosAlRegistro.php:226 |
| `config/services.php:76` | `services.registro_accesos.timeout` | `REGISTRO_ACCESOS_TIMEOUT` | app/Accesos/EnviarAccesoAlRegistro.php:78, app/Accesos/EnviarLoteDeAccesosAlRegistro.php:200 |
| `config/services.php:86` | `services.firma.timeout` | `FIRMA_TIMEOUT` | app/Firma/ApiSelloDeFirma.php:24 |
| `config/clave.php:25` | `clave.vigencia_minutos` | `RECUPERACION_CLAVE_MINUTOS` | app/Services/TokenRecuperacionService.php:63 (con 0 el enlace nace vencido) |

- El repo ya tiene `app/Support/VariableDeEntorno.php` y lo usa en `config/` (patrón a seguir).
- `app/Support/VariableDeEntorno.php` de este repo NO tiene `enteroPositivo`: agrégalo copiando el de `control-acceso-graneros/app/Support/VariableDeEntorno.php` (misma firma y semántica: entero ≥ 1 o el valor por omisión), con sus casos en el test del helper si existe.

- Test de configuración existente a seguir: `tests/Unit/ConfigEnvVaciaTest.php` (carga el archivo de config con el
  entorno manipulado).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Se reutiliza el helper `VariableDeEntorno` del repo.

## Tarea 1

- Test primero en `tests/Unit/ConfigEnvVaciaTest.php` (o un archivo hermano con el mismo arranque), un caso por
  clave de la tabla: con la variable ausente, `''`, `'0'`, `'-5'`, `'true'`, `'abc'` → vale su valor por omisión actual
  (el segundo argumento que hoy tiene el `env(...)`); con `'45'` → 45.
- Arreglo: cada clave de la tabla pasa a `VariableDeEntorno::enteroPositivo(env('<VAR>'), <omisión actual>)`. Ninguna
  otra clave cambia. Si el uso en `app/` re-castea con `(int) config(...)`, déjalo (el config ya no puede dar < 1).

Verificación (usa el comando de tests que indique el `CLAUDE.md` del repo; si corre en contenedor, el mismo; regístralo
tal cual):

```bash
bash "$S/verificar.sh" timeouts-con-piso 1 --rojo '<comando de pest del repo> tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" timeouts-con-piso 1 '<comando de pest del repo> tests/Unit/ConfigEnvVaciaTest.php'
```

Salida esperada: rojo con exit ≠ 0 por aserción (0 en vez del valor por omisión); verde con exit 0.

Commit: `fix(config): timeouts y topes con piso; una variable vacía o inválida ya no los deja en 0`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" timeouts-con-piso final '<comando>'`, todos con exit 0: la suite completa,
PHPStan y Pint con los comandos del `CLAUDE.md` del repo, más `red-team-fuzzer .` y
`universal-pattern-detector --with-semgrep .`. Una línea al CHANGELOG.

## Fuera de alcance

- Otras claves con `(int) env()` que no estén en la tabla (quedan anotadas en el informe del arquitecto).
- Cambiar valores por omisión.

PLAN_LISTO
