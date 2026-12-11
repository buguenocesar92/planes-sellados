# Plan maestro de arquitectura y ejecución MiniMax

Preparado el 26–27 de octubre de 2026. Pedido confirmado: corregir los pendientes de seguridad y CVE, con el mayor detalle posible y el máximo de subagentes **MiniMax reales** que admita la capacidad medida del host.

Este documento coordina varios repositorios. No sustituye sus planes sellados ni concede aprobación a código todavía no revisado. Cada implementación se ejecuta desde su worktree, con la copia sellada y el estado externo de `minimax-con-arquitecto-claude`. Los planes ya ejecutados se conservan; nunca resellarlos para borrar su base o rondas.

## 1. Resultado que debe producir el conjunto del trabajo

1. Corregir los defectos reproducidos de Redis, gestión de usuarios, recuperación de cuentas y privacidad de registros.
2. Actualizar las dependencias con advisories confirmados en venta-puestos y en la rama MFA, manteniendo compatibilidad demostrada.
3. Completar la mitigación PHP de upload_progress donde falta, verificando la configuración efectiva de la imagen candidata.
4. Conciliar la auditoría con lo que realmente instala cada Dockerfile: OCR no queda cubierto por auditar solamente requirements.txt.
5. Conservar los casos que requieren infraestructura, hardware o publicación explícita como pendientes concretos. No convertir una excepción de auditoría en un CVE corregido.
6. Entregar por frente: SHA base/final, diff acotado, commits por tarea, pruebas reales, auditoría, IDs y resultados de subagentes, revisión externa y estado de publicación separado.

No se exige un contador cero artificial: no eliminar pruebas, suprimir advisories, degradar controles ni romper equipos para producirlo. Si no existe una solución compatible, dejar el bloqueo reproducible y el criterio exacto de cierre.

## 2. Fuentes y precedencia

1. Instrucciones actuales del usuario y restricciones administradas.
2. `muni/AGENTS.md` y AGENTS del repo/worktree correspondiente.
3. Plan sellado de cada slug y revisión pendiente de su estado externo.
4. Este documento, los anexos técnicos y la evidencia de inventario.

Si dos instrucciones técnicas del plan resultan incompatibles, el constructor escribe `bloqueo.md` con las dos cláusulas y la evidencia. El arquitecto replantea; no escoger silenciosamente la cláusula más fácil.

La arquitectura sigue `/home/cesar/.config-claude/skills/minimax-con-arquitecto-claude/SKILL.md`. Los proveedores de revisión pueden seguir su cadena configurada. El **constructor** sigue siendo MiniMax; usar un arquitecto de respaldo no autoriza sustituir sus subagentes por otro proveedor.

## 3. Capacidad y coordinación real

- Un único coordinador de escritura/entrega por tarea y git-common-dir. No compartir índices ni hacer checkout/switch/reset/stash en un checkout ajeno.
- Un constructor principal MiniMax adicional a la vez en la cola nueva. Sus subagentes se asignan según archivos disjuntos y capacidad real. No inventar un máximo de slots.
- Máximo heredado del plan de campaña: un escaneo Strix y una construcción principal simultáneos. No duplicar los procesos de las colas anteriores.
- Antes de construir: medir `MemAvailable`; exigir al menos 14 GiB. Si no hay memoria o sigue otra construcción, esperar con el estado registrado; no matar procesos ajenos.
- Paralelizar investigación, implementación en archivos disjuntos y verificación independiente. Serializar instalaciones, regeneración de locks, integración de commits, pruebas sobre un mismo esquema y publicación.
- `claude-switch minimax` exporta el modelo principal y aliases de opus/sonnet/haiku/subagente a MiniMax. Registrar el proveedor/modelo efectivo y las invocaciones `Agent`/`Task`; el mensaje de intención no acredita que se hayan creado subagentes.
- Un aviso `unrecognized_model` del cliente no equivale a fallo de API. Determinar el resultado por código de salida, log, commits y verificación.
- Un subagente devuelve referencias y conclusiones, no volcados completos ni valores de secretos.

## 4. Identidad exacta de los frentes

Las rutas siguientes parten de `/home/cesar/Dev/muni/`. Los SHA definitivos de los planes existentes están en su `base.txt` externo; no inferir la base por el estado cambiante de develop.

| ID | Trabajo | Worktree | Rama | Slug |
|---|---|---|---|---|
| R00 | Rescate sin clave en el árbol | venta-puestos/.worktrees/sacar-rescate | feature/claude-sacar-rescate | sacar-rescate |
| R01 | Redis Discapacidad | discapacidad-graneros/.worktrees/redis-clave-discapacidad | bugfix/claude-redis-clave-discapacidad | redis-clave-discapacidad |
| R02 | Redis Seguridad | seguridad-graneros/.worktrees/redis-clave-seg | bugfix/claude-redis-clave-seguridad | redis-clave-seguridad |
| R03 | Redis Web | web-graneros/.worktrees/redis-clave-web | bugfix/claude-redis-clave-web | redis-clave-web |
| R04 | Host/reset y demo Licencias | licencias-graneros/.worktrees/host-reset-licencias | bugfix/claude-host-reset-licencias | host-reset-licencias |
| R05 | Borrado masivo y CSP RRHH | rrhh-graneros/.worktrees/borrado-masivo-rrhh | bugfix/claude-borrado-masivo-rrhh | borrado-masivo-rrhh |
| R06 | Tres MEDIUM ferias-api | .worktrees/continuacion-20261026-ferias-medios | bugfix/codex-strix-medios-20261026 | ferias-tres-medios-20261026 |
| R07 | CVE de dependencias venta-puestos | .worktrees/continuacion-20261026-venta-dependencias | hotfix/codex-dependencias-20261026 | venta-dependencias-20261026 |
| R08 | CVE de la rama MFA | .worktrees/continuacion-20261027-mfa-cve | bugfix/codex-cve-mfa-20261027 | mfa-cve-20261027 |
| R09 | PHP/upload_progress scaffold | .worktrees/continuacion-20261027-scaffold-php | bugfix/codex-upload-progress-scaffold-20261027 | scaffold-php-20261027 |
| R10 | PHP/upload_progress personas | .worktrees/continuacion-20261027-personas-php | bugfix/codex-upload-progress-personas-20261027 | personas-php-20261027 |

R08 parte de la rama remota MFA porque el defecto está en esa rama; develop/main ya tienen las versiones PHP/Node corregidas. No trasladar el conjunto de features MFA a develop como parte de este arreglo ni usar el checkout MFA local desactualizado como base.

Otros frentes se registran explícitamente: ferias-api/upload_progress PR #10; Control de Acceso HIGH PR #119; OCR/torchvision; paquetes con locks locales ignorados; Node del host; SIGDOM; riesgo Paramiko. No suponer que cada uno requiere otra construcción si ya está corregido o solo falta medirlo.

## 5. Preflight obligatorio de cada tarea

Antes de editar o instalar:

```bash
/home/cesar/Dev/scripts/sesion estado "$W"
test -f "$W/.git"
git -C "$W" rev-parse --show-toplevel
git -C "$W" rev-parse --git-common-dir
git -C "$W" status --short
git -C "$W" branch --show-current
git -C "$W" worktree list
```

La raíz devuelta debe ser exactamente el worktree previsto. Si falta `.git` o Git asciende al repo padre, detenerse. Nunca ejecutar reset para «arreglar» ese directorio. El directorio `seguridad-graneros/.worktrees/redis-clave-seguridad` es un ejemplo conocido que no debe usarse.

Registrar el SHA base completo y confirmar que es ancestro del HEAD de entrega. No sobrescribir cambios ajenos. Las ramas nuevas requieren fetch y comprobación del origen; si cambió un archivo determinante del diagnóstico, reevaluar el plan antes de sellarlo.

No leer `.env` reales, credenciales ni SOPS descifrado. Los tests usan configuración sintética, puertos loopback y bases con sufijo `_test`. No reutilizar una base productiva ni dar por hecho que un `docker compose exec` desde otro directorio ejecuta el worktree actual.

## 6. R00: rescate, publicación y Strix

Estado comprobado: commit `5ef90f794fed31c0f41e7f7eed3bc02c33196c0c`, redacción aprobada definitivamente por `claude-api`, rama publicada y PR #7 abierto hacia main. Tag local `evidencia/rescate-2026-10-15` conserva 43 archivos.

Aceptación del árbol:

- Cero archivos versionados bajo rescate/.
- Redacción limitada al valor de la clave en docs/re; no introducir el valor en un log o fixture.
- Build de app correcto; pretty/fidelidad recuperan el original desde el tag.
- Export de HEAD sin historial, `.git`, rescate, caches ni `.superpowers`; gitleaks real con redacción y salida 0 antes de cualquier LLM.
- Los ocho fallos unitarios previos se documentan comparados contra la base; no se declaran verdes.

El hook bloquea todos los tags y exige una excepción humana mediante HUMAN_OVERRIDE. La autorización específica está solicitada y sigue pendiente; no activarla por inferencia, desactivar hooks ni modificar allowlists para sortearla. Publicar la rama ya se completó sin excepción.

Una vez autorizado/publicado el tag: verificar SHA remoto de rama, objeto del tag y commit pelado; no fusionar PR. Solo después lanzar Strix sobre el export saneado, **no** sobre el checkout principal que conserva la evidencia anterior.

Escaneo autorizado: solo ferias-api y venta-puestos. Ferias ya tiene dos pasadas; no repetirlas por rutina. Venta pendiente: Claude Sonnet configurado, modo deep, 100 turnos, timeout 3 h y presupuesto máximo USD 65 dentro del total ya autorizado. Conservar bloqueo de secretos, aislamiento y un único escáner. `strix-venta.py` exige prueba de publicación y evita repetir un intento ya registrado.

## 7. R01–R03: Redis autenticado sin exponer la clave

Contratos comunes:

- Redis exige autenticación y no publica un puerto adicional.
- La contraseña se escribe en un archivo de configuración protegido con umask 077 y escape correcto; no aparece en argv, ps, JSON de command ni mensajes de error.
- Laravel valida `config('database.redis.default.password')` al arrancar en producción cuando cache/session/queue dependen de Redis. No usar env() después de cachear config.
- Rechazar vacío y los literales que Laravel transforma; probar valores tipados, entorno de test y ausencia de consumidores Redis.
- La app, worker y reverb reciben la misma configuración según el mecanismo propio del repo. No copiar el mecanismo de un sistema sobre otro ignorando sus pruebas.
- Un cambio en el código no acredita un despliegue. La contraseña real debe estar en SOPS antes de integrar/desplegar; no inventar una clave ni leerla para registrarla.

R01: T1 compose + tests JS; T2 guardia de producción + Pest; T3 documentación. La primera revisión pidió salida completa de suite y comparación de fallos previos, no cambios de diseño. MiniMax corrige esa evidencia antes de repetir revisión.

R02: conservar maxmemory 200mb/volatile-lru. Añadir configuración a cada bloque `!override` de prod; vision, transcriptor y osrm permanecen fuera. La comprobación de despliegue de la Tarea 3 es puntual; no rediseñar CI.

R03: la política de prod prohíbe secretos en environment. Redis lee el archivo montado solo lectura, conserva flags de memoria/persistencia y los tests de ComposeProduccion. No convertir la solución en REDIS_PASSWORD por environment. Probar PONG autenticado, NOAUTH sin autenticación y ausencia de clave en cmdline con un valor sintético. Preservar los symlinks con skip-worktree de ese worktree; no restaurarlos ni commitearlos por accidente.

Reparto: un subagente compose, otro guardia; coordinador integra y verifica. Las pruebas sobre una misma BD van serializadas. La documentación no autoriza ejecutar el despliegue.

## 8. R04–R06: autorización, recuperación y privacidad

### R04 Licencias

Archivos/contratos están en su plan sellado. Probar Host ajeno en recuperación y enlace mágico, y dominio legítimo en desarrollo/producción. Configurar raíz canónica desde app.url antes de generar el enlace; validar hosts sin aceptar subdominios arbitrarios. Mantener rutas y expiración legítimas.

Redactar la semilla de demo en documentación y trasladar el contrato a DEMO_TOTP_SEMILLA sin incluir el valor en ningún plan nuevo, test o informe. Registrar que el reenrolamiento/rotación del entorno real corresponde al owner; borrar el texto del árbol no rota el secreto histórico.

Validación: `make test`, `make stan`, `make pint-test`. No reemplazar por php artisan test si el repo lo prohíbe. Separar subagente de enlaces y subagente documental para evitar cambios sobre el mismo archivo.

### R05 RRHH

Probar la acción masiva real de Filament contra selección mixta: delegado, superadministrador y usuario común. Cada registro debe pasar la autorización delete; la selección no permite borrarse ni borrar un protegido. Verificar método de la versión instalada; no inventar API.

CSP: comprobar soporte real de nonce de Filament/Livewire/Alpine antes de retirar unsafe-inline. La prueba debe cargar el panel y observar errores de CSP. Si la versión no permite la garantía sin romper el panel, registrar bloqueo concreto y no declarar resuelto el XSS. No cambiar tests para tolerar un panel roto.

Validación: suite y Pint, más E2E del panel si existe. Un subagente autorización y otro CSP; coordinador resuelve conflictos y conserva contratos de UserPolicy.

### R06 ferias-api, tres MEDIUM

Especificación completa: `ferias-api-medios-plan.md`, con tests PHP completos, APIs contrastadas contra vendor y archivos exactos.

- Gestión delegada: permiso de operación más contención de permisos efectivos de la cuenta/rol. Cubrir permisos directos, múltiples roles, guard y superadministrador configurado. Validación de servidor y transacciones para que una denegación no deje credenciales o cuentas parcialmente guardadas.
- Login fallido: conservar evento e información mínima, sustituir identificador literal por huella HMAC estable y normalizada. Probar cuenta existente/inexistente, contraseña mal escrita en email, tipos malformados y ausencia de clave, sin nuevos logs de PII.
- Reset: generar desde el origen de app.url antes de firmar; cubrir la URL que Filament precarga y el camino directo del modelo. Verificar criptográficamente la firma y usar un token real en prueba, no solo buscar `signature=` en un string. Evitar mutación global de URL en Octane.

Tres subagentes con propiedad exclusiva de autorización, privacidad y recuperación; coordinador integra y ejecuta suite compartida una sola vez. No modificar el PR de Redis para incluir estos cambios.

## 9. R07: dependencias de venta-puestos

Especificación ejecutable completa: `venta-puestos-dependencias-plan.md`.

- Actualizar jsPDF, Astro/integración React y transitivas afectadas con versiones concretas verificadas y engines compatibles con Node disponible. No usar latest, npm audit fix --force, legacy-peer-deps ni bajar engines.
- Conservar React 19, Tailwind 3, tema, guarda de emuladores y output static. Sustituir la integración Tailwind incompatible por PostCSS equivalente según el plan, no migrar a Tailwind 4.
- Un único escritor de package.json/lock. Auditor investiga versiones; subagente de pruebas crea aceptación PDF/build/gRPC; otro analiza equivalencia CSS. Solo el coordinador instala y commitea.
- Probar import default y named de jsPDF con descargas reales y contenido PDF; no mocks que repliquen la implementación. El transporte gRPC se prueba en loopback.
- npm ci estricto, npm ls sin peers invalid, build estático y auditorías completas/dev y runtime. Cero críticos/altos; documentar moderados/bajos restantes con alcance.
- Comparar por nombre los fallos unitarios del baseline; nunca ocultarlos ni atribuirlos al upgrade sin evidencia. No leer ni integrar rescate/docs con claves para probar este cambio.

Si una versión necesaria exige actualizar Node del host, escribir bloqueo con paquete/versión/engines y volver al arquitecto. No ampliar esa operación desde un subagente de dependencias.

## 10. R08–R10 y cobertura CVE adicional

### Rama MFA

El lock versionado remoto conserva Livewire 4.4.7 y Symfony/Yaml 8.1.1; objetivos mínimos verificados Livewire 4.4.8 y Yaml 8.1.9. Filament 5.9.0 del remoto ya está fuera del aviso medido: no actualizarlo por confundirlo con el checkout local más viejo.

Node remoto conserva follow-redirects 1.16.0, Vite 7.3.6, undici 7.29.1 y Vitest 4.1.11. Las revisiones parche objetivo comprobadas en develop/main son 1.16.1, 7.3.7, 7.30.1 y 4.1.12. El plan específico debe concretar consumidores, peers y lock, evitando updates generales.

Separar subagente Composer, subagente npm y verificador. No ejecutar dos instalaciones sobre los mismos locks ni modificar las ramas de paquetes MFA para resolver una instalación. Las pruebas deben cubrir MFA y build existentes además de las auditorías. No mezclar el arreglo con la integración funcional del PR #164.

Los tres paquetes con composer.lock local ignorado se clasifican aparte: no publicar esos locks ni afirmar que se despliegan por sí mismos. Evaluar un mínimo versionado seguro de Livewire solo cuando su manifiesto y consumidores lo justifiquen; si se implementa, tiene plan propio, pruebas del paquete y auditoría en worktree separado.

### Scaffold y personas

Planes completos: `scaffold-upload-progress-plan.md` y `personas-upload-progress-plan.md`. Cambiar únicamente el INI ya copiado por cada Dockerfile y la prueba de aceptación correspondiente.

La prueba ejecuta PHP real cargando el INI fuente, con conf.d del host aislado, y demuestra que la opción estaba activa antes y queda apagada después. La imagen candidata se valida sin `-c`, `-d` ni INI montados que falseen el resultado; no arrancar la aplicación ni conectar a servicios reales para esta medición. Conservar upload_max_filesize, post_max_size y ajustes de memoria/cgroups existentes.

### OCR

Torch, torchvision y onnxruntime instalados fuera de requirements requieren auditoría explícita. OSV/PyPI devolvieron ausencia de advisories para las versiones consultadas, pero la consulta primaria CNA confirmó CVE-2026-65918 en torchvision. No aceptar ese falso limpio de agregación.

El plan OCR debe verificar una release CPU que contenga el arreglo y su pareja torch compatible; no inventar una versión, compilar Torch ni pinchar un commit arbitrario. Probar el decoder y el pipeline OCR afectado con datos sintéticos y límites de recursos. Si no existe release compatible, dejar una mitigación demostrada o bloqueo con evidencia. La ausencia de una entrada en pip-audit no cierra el CVE confirmado por CNA.

### Node del host, SIGDOM y Paramiko

- Node host: preparar resultado revisable con binarios/servicios afectados, versión corregida, validación de runners/herramientas y reversión. El plan original requiere aprobación de infraestructura y ventana; no sustituir /usr/bin, alias nvm o PATH de servicios desde una tarea de app.
- SIGDOM: diferenciar requirements versionado, lock Docker local sin versionar y entorno Windows real. Auditar el lock exacto sin apropiarse de archivos ajenos y obtener inventario autorizado del runtime efectivo. Sigue fuera de la campaña Strix con Claude limitada a dos repos.
- Paramiko: mitigación parcial ya integrada y riesgo residual aceptado por ProCurve. Paramiko 5 retira SHA-1 pero exige probar los equipos. No bloquear keys:ssh-rsa ni cambiar a 5 para dejar la auditoría verde sin validar hardware.

## 11. Protocolo de construcción, evidencia y revisión

Antes del código: escribir/correr la reproducción o aceptación correspondiente. Para actualización de dependencias, la auditoría real del lock afectado constituye evidencia roja; no crear tests que solo afirmen el número de versión. Después implementar el cambio mínimo y repetir las verificaciones pertinentes.

En verificacion.txt registrar por comando:

1. Directorio de ejecución y SHA.
2. Comando exacto sin secretos.
3. Salida completa, no solo tail ni «todo bien».
4. Código del comando original, no el de tee.
5. Rojo/verde observado, fallos previos comparados, límites y recursos externos necesarios.

No declarar pasada una suite que terminó a la mitad ni un proceso sin código de salida. Un error de DNS/registry no es una auditoría limpia. Un skip no demuestra el comportamiento que debía probar.

Antes de revisión ejecutar los escáneres estáticos requeridos por la skill y registrar resultados reales. Corregir hallazgos introducidos por el diff; una sugerencia de patrón con conveniencia=false no abre un refactor.

Los commits son locales, por tarea, Conventional Commits en español y sin atribución a IA. Usar git commit --only con rutas explícitas para evitar capturar índices ajenos. No editar plan, revisiones ni tests para conseguir aprobación.

Estados de la skill:

| Salida | Acción |
|---|---|
| 0, APROBADO | Revalidar HEAD, limpieza y versión revisada; registrar aprobación final |
| 2, CAMBIOS | MiniMax corrige exactamente los ítems; conservar historial y respetar rondas |
| 4, PROVISIONAL | Conservar pendiente externo; no publicar ni cerrar; avanzar solo a otro plan local independiente |
| 1/3/5/6 | Detener la cola afectada con error concreto y evidencia; no forzar proveedor, permisos o aprobación |

Una aprobación por otro proveedor en zona sensible puede ser provisional. No activar ARQ_PERMITIR_PROVISIONAL, HUMAN_OVERRIDE, no-verify ni desactivar Strix como remedio automático.

## 12. Ejecución serializada y recuperación

`cola.json` contiene los ocho frentes originales. `ejecutar-cola.py` valida worktrees/planes, espera colas heredadas y memoria, construye/revisa, conserva provisionales y no publica. Ya está lanzado; su PID está en cola-proceso.json y sus eventos en ejecucion.jsonl.

Los frentes CVE adicionales se incorporan a un manifiesto separado después de preparar sus worktrees y sellar sus planes. La segunda instancia usa el mismo bloqueo y espera a la primera; no reiniciar ni modificar el constructor en curso. Antes de relanzar comprobar PID, lock, log, HEAD, estado externo y posibles subagentes.

Un intento de worktree fallido se diagnostica. Si solo quedó una rama nueva idéntica a su base y no usada, se puede completar el registro sin -b tras verificarlo; si hay directorio común o estado ajeno, no limpiarlo ni operar dentro.

La segunda tanda no presume que un código salido de la primera esté publicado o desplegado. Coordinar cualquier mismo git-common-dir y conservar las revisiones pendientes.

## 13. Publicación y pendientes humanos

Publicación ya completada: venta-puestos PR #7 y ferias-api PR #10. Control de Acceso PR #119 existe; no hay autorización inferida para desplegarlo. Su validación previa debe distinguir los seis fallos atribuidos a baseline antes de presentarlo como completamente verificado.

El pin local de seguridad-graneros fue restaurado con aprobación y coincide con el escáner auténtico; se conserva como modificación local, sin desactivar hooks. No convertir ese rescate en permiso para repinear otros repos.

Pendientes concretos fuera de la construcción automática: excepción del tag de evidencia, claves reales en SOPS antes de Redis productivo, ventana/cambio de Node del host, decisión de despliegue de Control de Acceso y pruebas autorizadas de equipos para Paramiko. Preparar resultados revisables antes de solicitar cada aprobación; no repetir decisiones ya concedidas.

## 14. Criterio de cierre y entrega final

Por cada ID, el informe final contiene estado factual: pendiente, construyendo, cambios solicitados, bloqueado, provisional, aprobado, publicado, integrado o desplegado. No agrupar esos estados en «listo».

Para cerrar código: diff dentro de alcance, pruebas requeridas con resultado completo, auditorías válidas, regresiones controladas y aprobación final sobre el mismo HEAD/versión. Para cerrar un despliegue se requiere evidencia efectiva de runtime/servicios, no solo un merge o build.

Entregar una matriz de cobertura de advisories por paquete/versión/ref y de los casos aceptados o no medidos; conservar fuentes primarias y las diferencias de cobertura CNA/OSV. No afirmar «todos los CVE corregidos» si queda un CVE confirmado, una excepción, medición pendiente o infraestructura sin validar.

Documentos de apoyo: estado-cve.md; cve-php-cobertura.md; cve-node-cobertura.md; cve-runtimes-cobertura.md; network-discovery-objetivo.md; planes concretos por slug; y el anexo de subagentes/aceptación. Si un documento todavía está en preparación, su frente sigue pendiente y no se ejecuta sin plan sellado.

PLAN_LISTO
