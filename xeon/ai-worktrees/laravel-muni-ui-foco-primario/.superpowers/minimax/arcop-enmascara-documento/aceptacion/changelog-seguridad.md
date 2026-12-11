### Seguridad

- **El panel ARCOP mostraba el documento completo del titular** (Ley 21.719, minimización). La columna
  «Titular» del listado de solicitudes y la etiqueta del titular elegido en el alta armaban el texto con
  `titularDocumento()` entero, vía `EtiquetaDeTitular` de laravel-muni-shared. El alta verifica la identidad
  pidiendo la cédula en el mesón, así que quien tuviera `view_any_solicitud` podía copiar el RUN del listado al
  campo de la credencial sin tener la cédula delante. Medido en vivo en un sistema adoptante, que ya enmascaraba
  su buscador. Ahora el panel muestra lo justo para distinguir a dos vecinos: con un RUN, los últimos tres dígitos
  del cuerpo y el verificador (`•••678-5`); con otro documento, sus últimos tres caracteres; con uno vacío,
  «sin documento». Los casos anonimizado y huérfano no cambian. `titularDocumento()` sigue completo para la
  exportación, la supresión y la retención del módulo. Clase nueva `DocumentoEnmascarado`. Candado:
  `DocumentoDelTitularEnmascaradoTest` (HTML y estado de Livewire del listado y del alta, y la búsqueda global
  apagada).
- Lo que muestra el buscador de titulares lo sigue decidiendo el sistema adoptante (`BuscaTitulares::buscar()`):
  un buscador que arme su etiqueta con el documento completo lo vuelve a exponer en el selector del alta.

