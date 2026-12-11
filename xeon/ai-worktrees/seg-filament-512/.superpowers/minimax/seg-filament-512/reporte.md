# Reporte seg-filament-512

## Tarea 1 — diff de composer.lock (ningún MAYOR cambia)
filament/* 5.11.3 -> 5.12.2 (actions, filament, forms, infolists, notifications, query-builder, schemas, support, tables, upgrade, widgets)
livewire/livewire 4.4.8 -> 4.4.10 (parche posterior de 4.4, permitido por el plan)
laravel/prompts 0.3.27->0.3.28; league/csv 9.29.1->9.30.0; league/uri(+components,+interfaces) 7.10.0->7.10.1;
openspout 4.32.0->4.33.0; phpstan 2.3.5->2.3.7; rector 2.8.4->2.9.2;
symfony/{console,error-handler,event-dispatcher,finder,html-sanitizer,http-foundation,process,string,var-dumper} 8.1.x -> 8.2.0 (menor; la arrastra filament/livewire); http-kernel 8.1.12->8.1.13;
symfony/polyfill-deepclone nuevo v1.43.2.
`composer audit --locked`: sin avisos.

## Tarea 3 — estados de GateMfaLivewireTest (los dos `not->toBe(302)`)
Medidos con una copia temporal (revertida): «deja pasar … una vez verificado el segundo factor» (`/dashboard`) devuelve **500** (no 200 como se esperaba; ya no es el 404 falso — a investigar en otro carril, la aserción no cambió); «propia pantalla de verificación» (`/verificar-mfa`) devuelve **200**.
Los 9 tests de las cuatro pruebas quedaron verdes sin cambiar aserciones; PollDelPanelConLaSesionVencidaTest sigue afirmando 403 y pasa (no aplica D2).
