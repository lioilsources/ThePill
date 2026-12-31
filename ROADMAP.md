# ROADMAP — ThePill

Antistresová appka „Pilulka“: změkčuje ostré zprávy a koučuje před odesláním; Go `pill-core` (/classify, /soften, /coach) + Flutter appka s nativní klávesnicí (Android IME, iOS extension), 45 jazyků.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: rozestavěné (odchozí kouč a klávesnice hotové)
- Poslední commit 2026-12-15
- Sdílené balíčky: žádné; chybí Ol1n Pass, telemetrie, žádost o hodnocení

## Zbývá

- [ ] Fáze 0 a pilot: ověření se 5 páry, eval set ≥150 ostrých + ≥150 neutrálních zpráv, 4týdenní pilot (`PILL_PLAN.md` fáze 0 a 4; zda eval set pokrývá cíl, neověřeno, `data/eval/`)
- [ ] Fáze 1c příchozí změkčení: Android `NotificationListenerService` (v kódu nenalezen) (`PILL_PLAN.md` fáze 1c)
- [ ] Fáze 1d párování přes QR/kód + týdenní „teploměr“ páru (v kódu nenalezeno) (`PILL_PLAN.md` fáze 1d)
- [ ] Fáze 3 pojistky před launchem: on-device model/offline režim, GDPR zásady pro zprávy třetích osob (`PILL_PLAN.md` fáze 3; část pojistek v `core` už je, např. `degraded`)
- [ ] Fáze 5 launch: App Store + Play, párový režim 149 Kč/měs. nebo 990 Kč/rok, zvážit Ol1n Pass (`PILL_PLAN.md` fáze 5, `docs/release.md`)
- [ ] Fáze 2 Zombie Pill / Ochrana rodičů: hoax vrstva, default-SMS, role Opatrovník, deklarace pro Play (`PILL_PLAN.md` fáze 2, `Prompts/01-PILL_PLAN.md`)

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
