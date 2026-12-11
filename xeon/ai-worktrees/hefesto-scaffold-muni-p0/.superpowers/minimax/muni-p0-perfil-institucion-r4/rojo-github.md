# Rojo en GitHub del commit A (9b0d1bdda40cf399441d1d44157ec4aedb0eeb82), 10-dic

Ejecución: https://github.com/Hefesto-spa/hefesto-scaffold/actions/runs/48639992350 · job «Pint + Pest» 149486608488

```
   FAILED  Tests\Feature\PerfilDeInstitucionTest > it el rol…  QueryException   
  SQLSTATE[23000]: Integrity constraint violation: 1048 Column 'zona_horaria' cannot be null (Connection: mariadb, Host: 127.0.0.1, Port: 3306, Database: sistema_test, SQL: insert into `perfiles_institucion` (`nombre_oficial`, `nombre_corto`, `tipo_organizacion`, `pais_alojamiento`, `correo_contacto`, `telefono_contacto`, `direccion`, `dominio_publico`, `aviso_privacidad_url`, `canal_derechos`, `zona_horaria`, `color_primario`, `tenant_id`, `updated_at`, `created_at`) values (Municipalidad de Valle Claro, Valle Claro, gobierno, CL, ?, ?, ?, ?, ?, ?, ?, #1A4D8F, isla-a, 2026-12-10 17:28:44, 2026-12-10 17:28:44))
   FAILED  Tests\Feature\PerfilDeInstitucionTest > it el administrador guard…   
   FAILED  Tests\Feature\PerfilDeInstitucionTest > it vaciar…  QueryException   
   FAILED  Tests\Feature\PerfilInstitucionTest > it sin zona…  QueryException   
   FAILED  Tests\Feature\Sitio\PieDelSitioTest > it el pie se ve completo: a…   
   FAILED  Tests\Feature\Sitio\PortadaTest > it tiene skip link, landmarks y…   
   FAILED  Tests\Feature\Sitio\PortadaTest > it el pie muestra solo los dato…   
  Tests:    7 failed, 1 risky, 9 skipped, 4010 passed (21479 assertions)
```

Criterio (Tarea 3 punto 1): (a) fallan los siete esperados; el del administrator falla por el NOT NULL de zona_horaria, no por 302/403. (b) pasan: «guardar() sin permiso…», los dos de base caída y «cada excepción apunta…». (c) sin otros fallos.
