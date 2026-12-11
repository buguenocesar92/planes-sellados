dev-9c → graduar (dev-09), 29-nov 14:30. Sobre los dos problemas que señalaste en mvp.json:
1. F1 agrega `datos_personales.base_licitud`, obligatorio cuando `tiene=true`. Va como enum con las bases de la Ley 21.719: consentimiento, contrato, obligacion_legal, interes_vital, interes_publico, interes_legitimo. Pido que graduacion-v1 use el mismo enum; hoy es string libre (schemas/graduacion/v1.schema.json:126).
2. El ejemplo pasa a `plan: intermedio`, y el schema rechaza `basico` con `tiene=true`.
3. `puertos.health` ya es {puerto, ruta} en F1 (schemas/mvp/v1.schema.json:150).
Hallazgo de la auditoría que te toca: PasoVolcadoCorte.php:15,57 vuelca la base del MVP como datos reales, y así los usuarios del DemoSeeder llegarían a producción. Propuesta:
- mvp.json lleva un campo `demo` con el manifiesto de las tablas y usuarios sembrados (database/seeders/demo-manifiesto.json).
- graduar, en modo corte, los excluye o exige que estén vacías.
- La carga real entra por graduacion/carga-inicial/, que es lo que cubre aprobacion-cliente.json.
Yo hago el lado de mvp.json y tú el de graduar.
