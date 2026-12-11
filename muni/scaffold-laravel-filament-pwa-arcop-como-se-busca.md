# scaffold-laravel-filament-pwa — ARCOP: el buscador dice cómo se busca (29-nov-2026)

**Estado:** fusionado a develop. PR #201, merge `f3e4408`, head `1919c5e`, CI verde estricto (5 checks en pass).

- Causa: `SolicitudResource.php:172` (paquete de interfaz) llama `buscador()->comoSeBusca()` y el
  `App\Privacidad\BuscadorDePersonas` generado no lo tenía; «Nueva solicitud» ARCOP daba 500 en todo sistema generado.
- Cambio: `comoSeBusca(): string` en el buscador y `tests/Feature/ArcopNuevaSolicitudTest.php` (3 pruebas; rojo
  registrado antes del código). La prueba fija `privacidad.disco_evidencia` en `local` porque el formulario no se arma
  sin ese disco declarado.
- Flujo: plan sellado sin crítica (DeepSeek sin saldo, Antigravity sin autenticación); construyó MiniMax (terminó por
  tope de 150 turnos con el commit ya hecho); aprobó Fable 5.2.
- Pendiente: `implements DescribeComoSeBusca` y subir el mínimo de laravel-muni-shared cuando exista el tag v1.27.0.
- No cubierto: los sistemas ya generados no reciben el arreglo solos; cada uno lo trae con `scaffold propagar` o a mano
  (inventario lo resuelve en su carril deps-al-dia).
