Revisé las seis tareas del plan contra el código, los tests y `verificacion.txt`, y no encontré nada que corregir.

**Contraste con el plan**
- **Tarea 1:**
  - `Secreto::__debugInfo` ya no devuelve el largo.
  - `RedesProhibidas::BASE` suma `::ffff:0:0/96`, `::ffff:0:0:0/96`, `3fff::/20` y `2001:20::/28`, en ese orden y con sus RFC.
  - La interfaz `ValidadorDeIp` existe.
  - `crear(array $redesPropias, …)` lanza la excepción con el mensaje literal del plan cuando la lista viene vacía.
- **Tarea 2:**
  - `TransporteCurl::__construct(private readonly ValidadorDeIp $redes)` no trae valor por omisión.
  - La IP se normaliza y se revalida antes de `curl_init()`, y la usan tanto `CONNECT_TO` como la comparación con `PRIMARY_IP`.
  - Los errores se separan así: TLS en 35, 58 y 59; certificado inválido en 60, 83 y 91; el 7 es `ConexionRechazada`, en el orden del `match` que pide el plan.
  - `crear()` pasa la misma instancia de redes al cliente y al transporte.
  - `porArchivo` arma su propio `HostsPermitidos([$host])` y solo baja a http con `TlsFallido` o `ConexionRechazada`.
- **Tarea 3:**
  - `admiteCredencial` compara solo contra `hosts` y nunca contra `hostsSoloMedios`.
  - `autorizacionPara` sigue el orden Medio → https → host declarado → host de documentos.
  - El rechazo `RedireccionAHttp` va después de `exigirPlazo` y de `resolver`, y antes de `$saltos++`.
- **Tarea 4:**
  - La firma nueva lleva `$hostDeLaApi` y `#[\SensitiveParameter]` en el cuerpo y en los dos ayudantes que lo reciben.
  - Las comprobaciones siguen el orden 1 a 9 del plan.
  - La lista cerrada `OPERACIONES_ODOO` y `SERVICIOS_ODOO` está, con comparación estricta.
  - `json_encode` va sin `JSON_THROW_ON_ERROR`, y la `InvalidArgumentException` sale sin `previous`.
- **Tarea 5:**
  - El escáner vive en `src/Arquitectura` y tiene las cinco reglas, con `T_NEW`, `use function`, cadenas plegadas, la lista `AMBIGUAS` en posición de callable e `include` con URL.
  - `principal()` devuelve 0, 1 o 2.
  - `bin/red-segura-escanear` está tal cual el plan, es ejecutable y `composer.json` lo publica en `bin`.
  - Los tests y la fixture de evasiones son exactamente los del plan.
- **Tarea 6:** el README cubre todos los puntos que pide el plan, y quitó «El paquete no mira el contenido».

**Seguridad**
- No hay validador permisivo en `src/`: `SoloLoopbackDePrueba` vive solo en `tests/Soporte`.
- No hay secretos en el código, y ningún mensaje de excepción lleva cuerpo, URL ni `curl_error`.
- Los cambios no salen del paquete; `symfony/process` ya estaba en `require-dev`, así que no se agregaron dependencias.

**Verificación (`verificacion.txt`, contrastada con el código)**
- Aparece el rojo de la Tarea 1.
- Los comandos de la Tarea 6 y los de `final` salen con 0:
  - phpstan: `[OK] No errors`;
  - pint: `passed`;
  - gitleaks: `no leaks found`;
  - red-team-fuzzer: 0 altos y 0 medios;
  - universal-pattern-detector: 0 altos, 0 medios y 35 bajos de olores;
  - `bin/red-segura-escanear`: sale con 0.
- Pest: 337 pasan, 0 fallan y 0 se saltan.
- Sin bloquear el veredicto, Pest marca 2 avisos (`!`). Uno es el test de punta a punta con curl real, que el cambio no tocó. El otro no aparece en lo que leí, y no comprobé si alguno ya estaba antes.

VEREDICTO: APROBADO
