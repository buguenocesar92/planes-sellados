La objeción 2 está resuelta para modelos de clases distintas; la 3, para limitar la comprobación al bloque 0.3.0 y exigir la sección de seguridad. Quedan dos defectos concretos:

1. **Posible bypass entre guards.** La marca compara `$usuario::class`, ID y política, pero no identifica el guard o provider. Dos guards con el mismo modelo y el mismo ID pueden aceptar la marca de la otra cuenta lógica. Guarda y compara también la identidad del guard/provider efectivo; añade una prueba con dos guards, misma clase e ID.

2. **Validación estructural incompleta del CHANGELOG.** `filaConAccion()` acepta celdas que solo *contienen* los nombres esperados y filas con más de cuatro celdas; puede pasar con una tabla mal formada. Exige coincidencia exacta de las celdas 0.2.x, 0.3.0 y acción, exactamente cuatro celdas, y valida los encabezados de columna.

CRITICA: OBJECIONES
