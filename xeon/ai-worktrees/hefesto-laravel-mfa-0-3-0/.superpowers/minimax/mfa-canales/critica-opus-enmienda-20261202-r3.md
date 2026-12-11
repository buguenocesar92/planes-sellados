Ronda 3: las diez objeciones de la ronda 2 quedaron resueltas en `plan.md`. `PortadoAnticipadoInerteTest` pasa con código correcto y falla con código malo.

**Cómo quedó cada objeción**

1. **Puntos de corte de `canal('totp'|'passkey')`:** ahora es una regla general, que incluye `:358,942,950,1176,1181`. La comprobación con grep es parte obligatoria de la verificación de la Tarea 2.
2. **Resuelta.**
3. **Enlaces de T2a:** se quitaron los enlaces `PoliticaDeMfa→PoliticaMfa` y `AjustesMfa` de lo que T2b no registra. Quedan anotados como desvío aceptado de T2a, y las tres clases de `Support` van a `portado-anticipado.txt` con dueño `T3`.
4. **Resuelta.**
5. **Aserción de migraciones:** ahora mira las migraciones que publica el paquete y ya no la base del arnés. Comprobé el directorio: `dirname(__DIR__, 2).'/database/migrations'` es el que publica el proveedor (`HefestoMfaServiceProvider.php:180-184`). Hoy solo trae `crear_codigos_mfa_recuperacion` y `purgar_los_codigos_mfa_en_claro`, así que la aserción pasa ahora y falla cuando T4 o T5 agreguen sus stubs.
6. **Resuelta.**
7. **Comando literal de Pest:** quedó escrito en `plan.md:529`.
8. **Resuelta.**
9. **403 de la pantalla:** se agregó `MarcaDeVerificacion::marcar('email')` después de `actingAs`. `marcar()` existe en `src/Support/MarcaDeVerificacion.php:24`, así que `boot()` ya no corta con 403.
10. **Cobertura de `tiene()`:** se agregó el caso «el registro distingue lo registrado».

**El test frente a código malo**
- Registrar TOTP o passkey hace fallar los casos 1 y 2.
- Registrar las rutas de passkey, Telegram o ajustes hace fallar el caso 3.
- Publicar las migraciones de T4 o T5 hace fallar el caso 4.
- Si falta la protección `habilitado()`, `totpRegistrado` (`:950`) llama a `canal('totp')` sin condición, lanza `InvalidArgumentException` y hace fallar el caso 5.

Detalle menor, no bloquea: la regla del plan incluye `obtener('totp'|'passkey')`, pero el grep de verificación de `plan.md:530` solo busca `canal(...)`.

CRITICA: SIN_OBJECIONES
