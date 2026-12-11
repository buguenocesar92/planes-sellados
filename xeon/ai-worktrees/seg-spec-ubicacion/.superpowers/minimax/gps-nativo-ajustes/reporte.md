# Nota de verificación

El pánico no pasa por `TransporteHttpDelRastro` ni por `SubidaDeRastro`: la app lo manda por la acción HTTP `panico` de `turno.ts`, con `respetaLaCola: false`, antes de la cola de ubicaciones. Por eso se retiró el test que enviaba artificialmente `{"panico":true}` al transporte de lotes: no podía probar el criterio real. La ruta está en `resources/app-terreno/turno.ts:4086-4090`.
