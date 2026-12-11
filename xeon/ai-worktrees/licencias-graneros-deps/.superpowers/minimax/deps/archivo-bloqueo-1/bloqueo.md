# Bloqueo: Tarea 1 (Composer, #162) no se puede cumplir tal como está escrita

## Motivo

El plan pide dos cosas incompatibles:

- Punto 4: versiones iguales o mayores que las del PR #162, y ningún salto de versión mayor.
- Verificación 4 (`sin-mayores.sh`): salida 0. El script cuenta como mayor, en paquetes 0.x, el cambio de menor.

El propio PR #162 trae dos saltos que el script rechaza:

| Paquete | Base f3e42be | Lock del PR #162 | Resultado del update |
|---|---|---|---|
| spatie/laravel-permission | 7.4.2 | 8.5.0 (mayor 7 -> 8) | 8.5.1 |
| muni-graneros/laravel-muni-ui | 0.19.0 | 0.22.1 (0.x: 0.19 -> 0.22) | 0.22.4 |

Para cumplir «>= PR» hay que cruzar de mayor, y para no cruzar hay que quedar por debajo del PR.
Contradice además el diagnóstico («sin saltos de versión mayor») y «Fuera de alcance».

- `spatie/laravel-permission` no es dependencia directa. Según `composer why --locked`, la requiere
  `bezhansalleh/filament-shield`: 4.2.0 admite `^6.0|^7.0`; 4.3.1 admite `^6.0|^7.0|^8.0`.
- `muni-graneros/laravel-muni-ui` exige cambiar la restricción de `^0.19` a `^0.22`.

Evidencia en `verificacion.txt` (tarea 1): `composer.lock: 48 cambios, 2 saltos mayores`, exit=1.

## Estado del worktree

- Sin commits. `composer.json` y `composer.lock` quedan modificados y sin commitear.
- `composer.json`: filament-shield `~4.2.0` -> `~4.3.1`; laravel-muni-ui `^0.19` -> `^0.22`.
- `vendor/` está actualizado según ese lock.
- `composer update` terminó con «No security vulnerability advisories found».
- Se corrió con `--no-scripts`, como dice el plan: no se republicaron assets.
- No se ejecutaron las verificaciones 1 a 3 de la tarea ni las de `final`.
- Quedan por encima de la versión del PR, entre otros: laravel/framework 13.44.1, laravel/octane 2.26.0,
  rector/rector 2.9.2, muni-shared 1.26.0, livewire 4.4.10.

## Decisión que falta (arquitecto)

1. **Aceptar los dos saltos como excepción** y ajustar la verificación 4. Antes conviene revisar la guía de
   actualización de laravel-permission 8 (migraciones, configuración, API) y los cambios de muni-ui 0.20 a 0.22,
   incluidos sus assets publicados. La suite Unit sola no cubre roles ni permisos sobre MariaDB.
2. **Excluirlos:** dejar laravel-permission en 7.x (declarar el conflicto o la restricción) y muni-ui en `^0.19`,
   integrar el resto de #162 y sacar ambos de la lista del plan. Hay que comprobar que el resto resuelve así:
   no se probó.
