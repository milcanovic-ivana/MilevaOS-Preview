# MilevaOS preview

Interaktivni prototip programa MilevaOS (Future Systems Hub). Prototip služi za pokazivanje ideje. Podaci su ilustrativni, a stanje se briše kad se stranica osveži.

## Šta je u fascikli

- `index.html`: ceo prototip u jednom fajlu (učitavanje, prijava, kontrolna tabla, pozivi, partneri, radni prostori, zaposleni, znanje, automatizacije, nacionalni pregled, integracije, bezbednost, usklađenost, organizacija i asistent Mileva).
- `.nojekyll`: kaže GitHub Pages da objavi fajlove kakvi jesu.

Za fontove je potreban internet (Google Fonts). Bez interneta prototip i dalje radi, samo sa sistemskim fontom.

## Kako da postaviš preview na GitHub Pages

1. Napravi novi repozitorijum na GitHub-u, na primer `milevaos-preview`.
2. Otpremi sve fajlove iz ove fascikle (`Add file`, pa `Upload files`) i uradi commit na granu `main`. Fajl `.nojekyll` je skriven, pa proveri da je i on otpremljen.
3. Otvori `Settings`, pa `Pages`.
4. U odeljku `Build and deployment` izaberi `Deploy from a branch`, granu `main` i fasciklu `/ (root)`, pa `Save`.
5. Posle minut ili dva adresa će biti `https://TVOJE-IME.github.io/milevaos-preview/`.

## Napomene

- Na besplatnom nalogu GitHub Pages traži javan repozitorijum, pa svako sa linkom može da vidi prototip. Stranica ima `noindex`, što traži od pretraživača da je ne prikazuju, ali to nije zaštita.
- PIC broj na strani Organisation prepisan je iz probne verzije. Proveri ga pre objave.
