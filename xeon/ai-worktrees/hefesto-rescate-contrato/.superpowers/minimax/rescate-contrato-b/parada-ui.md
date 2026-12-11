# Parada de UI — panel de César (Tarea 5)

El plugin **no** está registrado en ninguna app host ni en ningún panel real. Solo existe en las pruebas y en el
servidor local de abajo. Hasta que César vea las capturas no se integra.

## Servir el panel en local (verificado: `/rescate/login` responde 200 y `/rescate` redirige al login)

Todo desde `packages/hefesto-rescate`, con `vendor/` instalado (`composer install`).

```
cp build/panel-local/testbench.yaml testbench.yaml   # si build/panel-local no existe, ver «Archivo de arranque»
vendor/bin/testbench serve --port=8765               # http://127.0.0.1:8765/rescate
# al terminar: Ctrl+C y   rm testbench.yaml          (testbench lee el yaml desde la raíz del paquete)
```

- Usa `tests/Panel/ProveedorLocal.php` (solo para mirar): SQLite en `build/panel-local/panel.sqlite`, la clave de la
  aplicación en `build/panel-local/app.key` (0600) y la habilidad `operar-rescates` abierta. `build/` está en el
  `.gitignore`.
- La primera petición migra y siembra un usuario y cinco rescates de muestra. El correo y la clave del usuario quedan
  en `build/panel-local/credenciales.txt` (0600, generada al azar; no se versiona). Para reiniciar: borrar
  `build/panel-local/` y volver a servir.
- `APP_ENV=testing` va en el yaml a propósito: fuera de `testing` el motor exige un almacén de nonces Redis (Tarea 1.0.6)
  y no arranca.
- Archivo de arranque (`build/panel-local/testbench.yaml`, no versionado): los providers de Filament que usa
  `tests/Panel/PanelTestCase.php`, más `Hefesto\Rescate\RescateServiceProvider`,
  `Hefesto\Rescate\Tests\Panel\ProveedorLocal` y `Hefesto\Rescate\Tests\Panel\PanelDePrueba`, y `env: {APP_ENV: testing}`.

## Pantallas a capturar (escritorio y móvil, claro y oscuro; foco por teclado en las acciones; el modal cierra con `Esc`)

1. Lista (ítem «Rescates» del menú) con los cinco rescates de muestra: columnas, badge de estado con texto, filtros por
   estado y por «espera a», orden por «en este estado desde».
2. Ficha en **`bloqueado`** (`bloqueado.cl`): infolist + acciones «Resolver bloqueo» y «Omitir y continuar» (la segunda,
   en rojo, con la consecuencia en el modal). Debe haber una sola tabla de eventos y ningún `datos`.
3. Ficha en **`esperando_revision_cesar`** (`revision.cl`): acción «Confirmar revisión» con el repeater de horas por
   código (enteros de 0 a 200, códigos distintos).
4. Ficha en **`vista_previa_gratis_despublicada`** (`denuncia.cl`): «Republicar vista previa gratis» y «Borrar vista
   previa gratis» (peligro).
5. Ficha en `diagnostico_fallido` (`fallido.cl`): «Reintentar diagnóstico» y «Aprobar host de medios» (que aparece en
   todo estado no final).

## Pendiente tras el visto bueno de César (plan aparte, fuera de alcance)

`composer require hefesto/rescate` en la app host, `->plugin(RescatePlugin::make())` en su panel, el permiso Shield
asociado a `operar-rescates` y el test «sin permiso no se ve ni en el menú» en la host.
