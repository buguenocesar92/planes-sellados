# Reporte seg-asterisk-lab-r6 (verificado el 2026-11-30)

Fuentes: GitHub Security Advisories (`gh api /repos/asterisk/asterisk|pjsip/pjproject/security-advisories`), NVD
(`services.nvd.nist.gov/rest/json/cves/2.0`) y `apk` en `alpine:3.22`. asterisk.org no se consultó directamente.

| Identificador | Fuente | Sev. | Componente | Corregido en | Estado |
|---|---|---|---|---|---|
| CVE-2025-47779 / GHSA-2grh-7mhv-fcfw | GHSA asterisk + NVD | alta | From mal formado (MESSAGE) | Asterisk 20.14.1 | verificado |
| CVE-2025-57767 / GHSA-64qc-9x89-rx5j | GHSA asterisk | alta | Authorization mal formada | 20.15.2 | verificado |
| CVE-2026-57194 / GHSA-3g56-cgrh-95p5 | GHSA asterisk + NVD | media | chan_unistim | 20.20.1 | verificado |
| CVE-2026-57187, 57185, 57191 | GHSA asterisk | alta | TCP/SDP UAF; MWI | 20.20.1 | verificado |
| CVE-2026-33069 | GHSA asterisk (baja) / GHSA-x5pq-qrp4-fmrj pjproject (media) | media | multipart | Asterisk 20.19.0; pjproject 2.17 | verificado |
| CVE-2026-32942 | GHSA-x2f3-ccvh-2rr2 / GHSA-g88q-c2hm-q7p7 | alta (pjproject) | ICE UAF | 20.19.0; pjproject 2.17 | verificado |
| CVE-2026-28799 | GHSA-x6qg-jfj6-6f93 / GHSA-8fj4-fv9f-hjpc | alta (pjproject) | presencia UAF | 20.19.0; pjproject 2.17 | verificado |
| CVE-2026-25994 | GHSA-rrfc-6662-c6hm / GHSA-j29p-pvh2-pvqp | alta (pjproject) | ICE username | 20.19.0; pjproject 2.17 | verificado |
| CVE-2026-29068 / GHSA-pqww-jrxr-457f | GHSA pjproject | crítica | RTP en pjmedia-codec | pjproject 2.17 | verificado |
| CVE-2026-32945 / GHSA-jr2p-p2w4-rr9q | GHSA pjproject | alta | parser DNS | pjproject 2.17 | verificado |
| CVE-2025-65102 / GHSA-w5vr-39x7-h8g5 | GHSA pjproject + NVD | alta | Opus PLC | pjproject 2.16 | verificado |
| GHSA-8cxh-7rcw-x2m7 | GHSA pjproject | media | H.263 | pjproject 2.18 | verificado |
| GHSA-g277-c8wr-vgv2, GHSA-87q4-47rc-6mv3 | GHSA pjproject | alta | INVITE / SDP | sin versión corregida (<= 2.17) | verificado |

20.15.1 aparece como versión corregida de CVE-2025-49832 y CVE-2025-1131 (medias), no de los avisos de la lista de Opus.

Contenedor: `asterisk -V` = 20.11.1; `apk info -v` = asterisk-20.11.1-r6, pjproject-2.15.1-r0; `pjsip show version` = 2.15.1
(sistema). `apk policy` en alpine:3.22 con índice actualizado: solo esas versiones; el Dockerfile no cambia.
Releases upstream de pjproject existentes: 2.16, 2.17, 2.18 (no empaquetadas en Alpine 3.22).

GHSA-g277-c8wr-vgv2 y GHSA-87q4-47rc-6mv3: `patched_versions` nulo, rango `<= 2.17` (2.18 fuera del rango, sin parche declarado); el cutover pide volver a consultarlos.
