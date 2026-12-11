# bloqueo nucleo-comun-r9b (opción B)

Tarea 4: el rojo no falló como el plan espera

```
                                                                                                                                                  [39m [90m0.07s[39m  

  [39;41;1m FAIL [39;49;22m[39m Tests\Generador\Modulos\Comun\HistorialDeTransicionesTest[39m
  [31;1m⨯[39;22m[90m [39m[90mit una transicion sobre una fila de otro tenant se rechaza y no deja historial[39m[90m                                                                                                                                                                                                                                                                                                                      [39m [90m0.08s[39m  
  [31m────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Generador\Modulos\Comun\TenantTest[22m [90m>[39m it una fila de otro tenant traida sin scope no se puede guardar ni borrar                                                                                                                                                                                                                                                                                 
[39;1m  Expected: [39;22m[31mblind_index_key_missing[39m[39;1m

  To contain: [39;22m[32mHefesto\Modulos\Comun\Tenancy\TenantAjeno[39m

  at [32mtests/Generador/Modulos/Comun/TenantTest.php[39m:[32m131[39m
    127▕ 
    128▕ it('una fila de otro tenant traida sin scope no se puede guardar ni borrar', function () {
    129▕     Arranque::conTenant('A');
    130▕     $ajena = ModeloDePrueba::withoutGlobalScopes()->findOrFail('01JAAAAAAAAAAAAAAAAAAAAAB1');
  ➜ 131▕     expect(fn () => $ajena->update(['correo' => 'a@ejemplo.cl']))->toThrow(TenantAjeno::class)
    132▕         ->and(fn () => $ajena->delete())->toThrow(TenantAjeno::class);
    133▕     $fila = DB::table('com_pruebas')->where('id', '01JAAAAAAAAAAAAAAAAAAAAAB1')->first(['tenant_id', 'correo']);
    134▕     expect($fila->tenant_id)->toBe('B')->and($fila->correo)->toBeNull();
    135▕ });

  [33m1   [39m[39;1mtests/Generador/Modulos/Comun/TenantTest.php[39;22m:[39;1m131[39;22m

  [31m────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Generador\Modulos\Comun\TenantTest[22m [90m>[39m it sin tenant resuelto tampoco se guarda una fila traida sin scope                                                                                                                                                                                                                                                                                        
[39;1m  Expected: [39;22m[31mblind_index_key_missing[39m[39;1m

  To contain: [39;22m[32mHefesto\Modulos\Comun\Tenancy\TenantAjeno[39m

  at [32mtests/Generador/Modulos/Comun/TenantTest.php[39m:[32m149[39m
    145▕ 
    146▕ it('sin tenant resuelto tampoco se guarda una fila traida sin scope', function () {
    147▕     Arranque::conTenant(null);
    148▕     $fila = ModeloDePrueba::withoutGlobalScopes()->findOrFail('01JAAAAAAAAAAAAAAAAAAAAAA1');
  ➜ 149▕     expect(fn () => $fila->update(['correo' => 'x@ejemplo.cl']))->toThrow(TenantAjeno::class);
    150▕ });
    151▕

  [33m1   [39m[39;1mtests/Generador/Modulos/Comun/TenantTest.php[39;22m:[39;1m149[39;22m

  [31m────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────[39m  
  [41;1m FAILED [49;22m [1mTests\Generador\Modulos\Comun\HistorialDeTransicionesTest[22m [90m>[39m it una transicion sobre una fila de otro tenant se rechaza y no deja historial                                                                                                                                                                                                                                                           
[39;1m  Exception with message "Hefesto\Modulos\Comun\Tenancy\TenantAjeno" not thrown.[39;22m

  at [32mtests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php[39m:[32m61[39m
     57▕     $m = ModeloDePrueba::create([]);
     58▕     Arranque::conTenant('A');
     59▕     $ajena = ModeloDePrueba::withoutGlobalScopes()->findOrFail($m->id);
     60▕     Event::fake([StateTransitioned::class]);
  ➜  61▕     expect(fn () => $ajena->transition('emitir', new TransitionContext))->toThrow(TenantAjeno::class);
     62▕     expect(DB::table('com_pruebas')->where('id', $m->id)->value('estado'))->toBe('borrador')
     63▕         ->and(DB::table('com_transiciones')->count())->toBe(0)
     64▕         ->and($ajena->estado)->toBe('borrador');
     65▕     Event::assertNotDispatched(StateTransitioned::class);

  [33m1   [39m[39;1mtests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php[39;22m:[39;1m61[39;22m


  [90mTests:[39m    [31;1m3 failed[39;22m[90m (3 assertions)[39m
  [90mDuration:[39m [39m0.71s[39m

el rojo no falla por el defecto esperado

```
