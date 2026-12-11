# Plan (sellado a posteriori): vigilante de vencimientos municipal

## Diagnóstico
Faltaba un aviso de vencimiento de certificados TLS y registro de dominios de Graneros. Construido: `vigilar-vencimientos.sh` (ciclo principal, modo `--vigilante`), `config/dominios.conf`, `systemd/*`, `instalar.sh`, `tests/vigilar.bats`. Avisos por `avisar-telegram` (TELEGRAM_ENV opcional); sin credencial propia.

## Patrones de diseño (Refactoring Guru)
¿Amerita patrón? No. Script procedural pequeño de un solo flujo; un patrón añadiría indirección sin beneficio.

## Tarea 1 — Vigilante con umbrales 30/14/3, una vez por vencimiento
Tests de aceptación (tests/vigilar.bats): 31 días no avisa; 30 avisa una vez; 14 y 3 avisan; renovación reinicia; dominio caído da advertencia sin romper el resto; mensaje sin IP ni `://`; fallo de Telegram no marca umbral; vigilante alerta tras 3 días sin éxito; estado atómico.
Verificación: `bats tests/vigilar.bats`

## Fuera de alcance
Whois scraping, RDAP de .cl (no disponible), dominios de Hefesto, credencial Telegram propia.

PLAN_LISTO
