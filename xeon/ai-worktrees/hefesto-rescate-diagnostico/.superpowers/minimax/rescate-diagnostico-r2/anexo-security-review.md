# Revisión de seguridad del carril (la que pide el plan, 11-dic)

Revisión de solo lectura del diff `6b94326d…5fe4675` del paquete `packages/hefesto-rescate` (82 archivos), con
`hefesto-red-segura` como frontera de SSRF (preexistente). Sin push, sin PR, sin despliegue.

## Veredicto

**Sin hallazgos altos.** El diagnóstico no sale del dominio del cliente ni guarda texto del origen, y eso está
garantizado por:

- toda petición sale por `SondaDeOrigen::pedir()` → `ClienteDeOrigen::obtener()`
  (`src/Diagnostico/SondaDeOrigen.php:69`); la lista blanca es igualdad exacta de host
  (`packages/hefesto-red-segura/src/Politica/PoliticaDeHosts.php:13`);
- la redirección a otro host se rechaza y se anota, sin seguir (`ClienteHttpSeguro.php:88`,
  `SondaDeOrigen.php:74`);
- la IP fijada se valida contra las redes privadas (`ClienteHttpSeguro.php:301`, `TransporteCurl.php:129`);
- las cabeceras de más de 64 KiB y las numéricas absurdas se descartan (`TransporteCurl.php:69`,
  `src/Diagnostico/Diagnosticador.php:646`);
- del origen solo se guardan hechos acotados: títulos de 300 caracteres neutralizados
  (`src/Diagnostico/TextoDelOrigen.php:15`), slugs con regex e identificadores de formulario
  (`src/Diagnostico/PaginaLeida.php:171`); nunca HTML;
- las IP privadas no se alcanzan porque el dominio exige una prueba de propiedad vigente
  (`src/Jobs/DiagnosticarRescate.php:96`).

## Hallazgos y cierre

| # | Severidad | Hallazgo | Cierre |
|---|---|---|---|
| 1 | media | Una página hostil con cien mil enlaces se guardaba entera; con las páginas de la muestra el worker se quedaba sin memoria (unos 4 GiB medidos), el trabajo se perdía sin `failed()` y el barrido lo reencolaba en bucle | **Corregido** (`5fe4675`): `PaginaLeida::TOPE_COLECCION` acota a 2 000 los destinos, las imágenes y los formularios de cada página. Test: `una página hostil con miles de enlaces no deja la memoria sin control` |
| 2 | baja | `plan_preliminar` sin tope de tamaño: 10 000 URLs de 2 KiB son unos 21 MB de JSON en una fila | **Aceptado sin cambio**: solo lo provoca un sitemap forjado por el propio cliente y el motor no guarda nada de otros dominios. Anotado para el carril 4 (extracción), que es quien escribe el plan |
| 3 | baja | El diagnóstico siempre usa la cola `rescate-pago` e ignora `colaPara()` | **Aceptado sin cambio**: el diagnóstico es siempre del camino de pago (§7.1); el camino gratis es de la vista previa, del carril 4. La cola de diagnóstico es la de pago por diseño del plan |
| 4 | baja | Una portada que redirige a otro host aborta todo el diagnóstico sin dejar el gap `redireccion_externa` | **Aceptado sin cambio**: es el comportamiento fail-closed que pide el plan (§9.1, la redirección externa se rechaza y no se sigue). El gap de la redirección se emite en las peticiones menores |

## Lo que la revisión no pudo comprobar

- El despliegue del motor (el worker que consume `rescate-pago` y su límite de memoria) no está en el compose
  del repositorio: el hallazgo 1 se corrigió en el código, pero el límite real del worker depende del despliegue.
- `hefesto-portal` y el panel Filament (no renderizan todavía el diagnóstico). El título neutralizado no escapa
  `<` ni `"`: si el portal lo pinta sin escapar, hay XSS almacenado. Hoy no sale del motor (queda solo en la base),
  así que queda como aviso para el carril del portal.
