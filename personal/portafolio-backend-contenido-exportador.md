# portafolio-backend: contenido-exportador — aprobado (30-nov-2026)

**Estado:** aprobado en la ronda 5. Rama `feature/contenido-exportador` (6 commits sobre `6ea8958`, último `376ddba`),
**solo en local**: el repo todavía no tiene remoto. **No está integrada en `develop`**: la pantalla de casos es nueva y
espera que César la vea.

## Qué quedó

- **Modelo `Caso`** bilingüe (es/en) con estados borrador/publicado y barreras de negocio (slug estricto, textos en
  ambos idiomas para publicar).
- **Exportador de instantánea firmada** (Ed25519): `php artisan contenido:exportar` escribe `manifiesto.json`,
  `manifiesto.sig` y `contenido.json` solo con lo publicado, más el puntero `actual.json` firmado.
  `php artisan contenido:generar-clave` crea la clave privada (0600, fuera del repo) e imprime solo la pública.
- **Pantalla de casos** en el panel Filament, con `CasoPolicy`. `administrator` recibe los seis permisos de Caso.

## Evidencia

- Suite completa: 896 pasan, 26 omitidos, 1 riesgoso, ninguno falla. PHPStan nivel 8 sin errores. Pint sin diferencias.
- Escáneres estáticos sin hallazgos; sin claves privadas en el repo.
- **Prueba de extremo a extremo (arquitecto, datos de demostración):** clave generada, un caso publicado y un borrador,
  `contenido:exportar` y build del sitio Astro con `CONTENIDO_EXIGIR=true` y la clave pública real. El sitio generó
  `/cases/demo-e2e-uno` en ambos idiomas, el borrador no salió en la instantánea, y con un byte alterado el build
  abortó con `hash_distinto`.

## Quién hizo qué

- Construyó Claude (sonnet): MiniMax sin saldo.
- Revisó Claude: Fable en las rondas 1 a 3, sonnet en las rondas 4 y 5 (la que aprobó). Codex y Copilot sin cuota.
- Plan sellado sin crítica externa (DeepSeek sin saldo).

## Desvíos

- Dos defectos del plan corregidos por decisión del arquitecto: hora de prueba en UTC y conteo de policies (4→5).
- La compuerta rechazó la ronda 2 por verificaciones cortadas por el tope de 10 minutos de la herramienta. El registro
  se archivó intacto (`verificacion-archivo-1.txt`) y el arquitecto corrió la verificación final de las rondas 2 y 3.
- El commit base se hizo sin el gancho de PHPStan (no había contenedor); PHPStan pasó después sobre todo el árbol.
- `CasoInvalido` (subclase de `DomainException`) para que el formulario muestre el error en el campo y no un 500.

## Pendiente

- **Mostrar la pantalla de casos a César** antes de integrar en `develop`.
- Los escáneres estáticos casi no cubren el código nuevo de `app/`: la revisión de seguridad fue lectura manual.
  Queda para el barrido de calidad (`/security-review` y escaneo completo).
- En producción la clave privada debe vivir fuera de `storage/app/private` (variable `CONTENIDO_CLAVE_PRIVADA_ARCHIVO`).
- La base de desarrollo quedó con dos casos de demostración (`demo-e2e-uno`, `demo-e2e-borrador`) y una clave de
  desarrollo generada.
- Siguientes planes: perímetro y TOTP, publicación de la instantánea (R2 y flujo del sitio), resto de modelos.
