# Estado de la coordinación muni (dev-9e), pausa hasta el 10-dic-2026

Decisión de César (6-dic): hasta el 10-dic, Claude solo trabaja en producción y en seguridad crítica. Se retoma con Codex y MiniMax.

## Hecho el 6-dic
- Commits `--no-verify` de seg-release-integracion (889b62b3..1bc78a20): pasan el pre-commit completo (sin archivos sensibles; Pint y PHPStan en verde; sin atribución a IA). No hizo falta PR de arreglo.
- `APLICAR_MIGRACIONES=false` en los 9 repos que la tienen.
- Respaldos del VPS: plataforma #148 fusionado e instalado. Hay 14 islas con respaldo diario, y el primer respaldo de las 6 nuevas está verificado. Informe: `vps-respaldos-integridad-20261206.md`.
- secretos #53 fusionado en main (13c47563). Entra en vigor con el próximo despliegue de seguridad.
- El clon `caschile-test` no existe en el Xeon: no hay riesgo de credenciales.
- Plan CAS archivado (`archivo/`) porque César lo canceló.

## Pendiente (ver dueño)
| Tema | Dueño | Cuándo |
|---|---|---|
| R2 (copia externa de respaldos) | César carga las credenciales con `configurar-r2.sh`; dev-9e verifica la subida | Cuando César lo cargue |
| Correo Graph de inventario | dev-2a | Sigue (producción) |
| laravel-muni-mfa #30 (^0.24): merge y tag v1.26.4 | César | — |
| #396 r4 (seguridad): ¿ya integrado en v1.3.13? Verificar antes de reconstruir | dev-9e | 10-dic |
| Passkeys obligatorias en roles administrativos (mfa) | Codex, con plan de dev-9e | 10-dic |
| VLAN y corte de la red plana hacia CAS (solo diseño) | Codex, con plan de dev-9e | 10-dic |
| Instrumentos formales de ciberseguridad | dev-2a | 10-dic |
| Plazo ARCOP configurable y aviso de vencimiento (shared) | dev-78 | 10-dic |
| Plataforma: 7 PR de Dependabot y el resto de #142 (uptime-kuma 27 HIGH/CRITICAL hasta el 12-dic) | dev-78 | 10-12-dic |
| muni-ui #51/#54/#57, dispositivos #135 y los 6 PR de dev-11 | dev-86 | 10-dic |
| feria #166 y la migración de filament-shield 4.3, venta-puestos #119 | dev-24 | 10-dic |
| venta-puestos: IAM de Firebase | César | — |
| API de pagos sobre los SP `TES_*` | Por asignar; requiere revisar el contrato con CAS (G1) | Cuando César decida |
| Revisión legal del plazo ARCOP (Ley 21.719) | Jurídica | — |
| H-1: comprobar en el notebook que ya no quedan zips de inclusión de ago-oct y anotar la fecha en la bitácora | dev-9e (aviso a ciberseguridad para cerrar la sección 5.1) | ~22-dic |
