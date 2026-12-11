# scaffold-laravel-filament-pwa — máscara del documento en el buscador (PR #208)

Fusionado a develop el 2026-12-01 (merge `7c895893`, head `1c207627`). CI verde estricto: 5 checks en pass
(Pint + Pest, Proyecto generado, Playwright E2E, Trivy, gitleaks), leído dos veces sobre el mismo head.

## Qué cambia
- El buscador de personas del panel ARCOP muestra el documento enmascarado en vez de completo.

## Pendiente
- Cuando salga muni-ui 0.23.2, la máscara debe delegar en `Muni\Ui\Filament\Privacidad\DocumentoEnmascarado::de()`
  (carril aparte, coordinado con dev-5d).
- #207 (candado del nonce): actualizado con develop (head `abfc8821`), espera CI. Su corrida anterior falló solo en
  «Secretos (gitleaks)» por un error de descarga del binario (curl 22), no por un hallazgo.
- PR de docs de seguimiento tras fusionar #207.
