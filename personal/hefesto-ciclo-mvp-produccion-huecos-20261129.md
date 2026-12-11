# Ciclo MVP → producción Hefesto: huecos (29-nov, auditoría Fable)

La cadena no se puede recorrer de punta a punta hoy. Bloquean: scaffold mvp (F2/F3), hefesto desplegar (dev-96, solo spec), datos demo que el corte vuelca a producción, F8 sin alcance.

| # | Etapa | Hueco | Severidad | Dueño | Cubierto |
|---|---|---|---|---|---|
| 1 | graduar/mvp | PasoVolcadoCorte vuelca la base del MVP como datos reales: usuarios del DemoSeeder llegarían a producción | bloquea | mío + dev-09 | NO |
| 2 | despliegue | `hefesto desplegar` sin código (0 commits); --aplicar/--cortar/--retirar sin plan | bloquea | dev-96 | parcial |
| 3 | mvp | `scaffold mvp` y `requerimientos:exportar` no existen | bloquea | mío | F2, F3 |
| 4 | mvp/despliegue | F8 sin fila ni alcance; dónde vive el token de Coolify | bloquea | mío | parcial |
| 5 | Studio/graduar | aprobacion-cliente.json a mano; nadie la emite desde Studio (Ley 21.719) | importante | mío | NO → S4b |
| 6 | mvp→graduar | F3 no declara dependencias de la compuerta (registro:tratamiento, test:wcag, scaffold.json, smoke, imagen.yml) | importante | mío | NO |
| 7 | toda | sin prueba de contrato punta a punta; graduacion/v1.schema.json copiado, no verificado por hash | importante | sin dueño | NO |
| 8 | CI/CD | dos caminos de despliegue (desplegar.yml en develop vs GHCR firmada) sin reconciliar | importante | dev-96 prob. | NO |
| 9 | CI/CD | alta del repo del cliente (RUNNER_CI, COMPOSER_GH_TOKEN, environment) y si el código de clientes corre en VMs compartidas con la muni | importante | mío + César | NO |
| 10 | observabilidad | alertas y monitoreo apagados en Contabo; --cortar las exige | bloquea corte | César/dev-96 | decisión |
| 11 | observabilidad | sin agregación de logs ni scraper de /metrics | mejora | sin dueño | NO |
| 12 | respaldo | respaldos_activo=false; Coolify/Supabase sin respaldo | importante | César/dev-96 | decisión |
| 13 | graduar→mvp | nadie retira el MVP de Coolify tras graduar | mejora | mío (F8) | NO |
| 14 | Studio | S0 sin commitear; usuario Unix inexistente y nombre doble (hefesto-runner/hefesto-studio) | importante | mío + César | S0 |
| 15 | import | module add en PR #141 sin fusionar | importante | sesión import | sí |

Carriles nuevos míos: C1 contrato de datos demo (con dev-09), F8 alcance completo + retirar, F9 prueba de contrato de la cadena, S4b aprobación del corte, F3 --publicar con alta del repo.
