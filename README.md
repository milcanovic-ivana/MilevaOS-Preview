# MilevaOS preview

Interaktivni prototip programa MilevaOS (Future Systems Hub) sa novim logotipom. Prototip je za pokazivanje ideje i ne koristi stvarne podatke.

## Šta je u repozitorijumu

- `index.html`: ceo prototip (prijava, kontrolna tabla, pretraga poziva, partneri, radni prostori, interno znanje, organizacija, asistent). Radi bez servera i bez interneta.
- `kontrolna-tabla/index.html`: tri predloga izgleda kontrolne table.
- `materijali/`: PDF sa predlogom logotipa i PDF sa idejom „kuća koja se gradi“.
- `.nojekyll`: kaže GitHub Pages da objavi fajlove kakvi jesu.

## Kako da postaviš preview na GitHub Pages

1. Napravi novi repozitorijum na GitHub-u, na primer `milevaos-preview`.
2. Otpremi sve fajlove iz ove fascikle (`Add file`, pa `Upload files`) i uradi commit na granu `main`.
3. Otvori `Settings`, pa `Pages`.
4. U odeljku `Build and deployment` izaberi `Deploy from a branch`, granu `main` i fasciklu `/ (root)`, pa `Save`.
5. Posle minut ili dva adresa će biti `https://TVOJE-IME.github.io/milevaos-preview/`.

Kontrolna tabla sa tri predloga je na `.../milevaos-preview/kontrolna-tabla/`.

## Napomene

- Na besplatnom nalogu GitHub Pages traži javan repozitorijum, pa će svako sa linkom moći da vidi prototip. Stranice imaju `noindex`, što traži od pretraživača da ih ne prikazuju, ali to nije zaštita. Za privatan preview treba plaćen plan.
- Podaci o partnerima i pozivima su izmišljeni primeri. PIC broj u stranici Organizacija je prepisan sa tvoje slike, pa ga proveri pre objave.
- Stanje u prototipu se briše kad se stranica osveži.
