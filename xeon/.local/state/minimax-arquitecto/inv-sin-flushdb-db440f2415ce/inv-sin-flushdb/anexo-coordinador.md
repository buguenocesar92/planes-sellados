# Anexo del coordinador (4-dic)

Corrección del arquitecto a su propio test, Tarea 1: la aserción `->not->toMatch('/flushdb|flushall/i')` choca con el comentario que el mismo plan exige en el paso 5 (menciona «FLUSHDB» para explicar el ACL). Debe mirar solo líneas ejecutables, no comentarios:

```php
        ->not->toMatch('/^(?!\s*#).*\bflush(db|all)\b/im')
```

El resto del test queda igual. Verde en la primera corrida: 98 passed, 1 failed (solo esa aserción).
