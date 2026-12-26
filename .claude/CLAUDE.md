# bezdetki.pl — ustalenia

Strona „Rowerowy Mleczarz": mobilny serwis tubeless, Warszawa. Statyczny HTML, GitHub Pages publikuje gałąź `main`.

**Repozytorium jest publiczne.** Nie zapisuj tu marż, kosztów, podatków, analizy konkurencji ani danych klientów. Takie rzeczy idą do `pomysl-serwis-tubeless.md` (w `.gitignore`).

## Jak pracujemy

- Nowe ustalenia z właścicielem dopisuj do tego pliku, z datą, w tym samym commicie co zmiana na stronie.
- Zmiany rób na gałęzi roboczej, jedno zadanie = jeden commit. Do `main` scalaj dopiero, gdy właściciel powie „publikuj": to od razu zmienia żywą stronę.
- Przed pracą pobierz aktualny kod (`git fetch`), bo projekt bywa otwierany z różnych kopii.
- Przy zmianie treści podbij „Wersja strony: RRRR.MM.DD" w stopce i `lastmod` w `sitemap.xml`.
- Po zmianie ceny lub zasady przeszukaj cały `index.html`. Te same informacje są w nagłówku, ramce „w skrócie", cenniku, dopłatach, pytaniach, danych `FAQPage` i gwarancji.

## Zasady treści

- Żadnych zmyślonych faktów, opinii, liczb klientów ani zdjęć ze stocka udających realizacje. Gdy czegoś brakuje: `TODO(właściciel): <pytanie>`.
- Nie podawaj marek mleka ani taśm.
- Nie zmieniaj cen ani zasad bez decyzji właściciela.
- Niczego nie usuwaj z cennika i zasad bez decyzji. Można zmieniać kolejność i sposób pokazania.
- Zachowaj styl strony: konwencja „urzędu" i baru mlecznego.
- Bez nowych zewnętrznych skryptów, trackerów i fontów z CDN.
- Na telefonie bez przewijania widać cenę za jeden rower i przycisk do wysłania zdjęć. Cennik zaczyna się najdalej na trzecim ekranie (390×844).

## Decyzje właściciela

| Data | Temat | Decyzja |
|---|---|---|
| 2026-12-24 | Nieosadzona opona | Koła zakwalifikowane po zdjęciach: klient nie płaci nic. Bez kwalifikacji: 80 zł za dojazd |
| 2026-12-24 | Nazwa | Marka „Rowerowy Mleczarz", adres bezdetki.pl. DevOnBike zostaje w „Kierowniku punktu" jako osoba i kanał YouTube |
| 2026-12-24 | E-mail | Na razie devonbike@gmail.com |
| 2026-12-24 | Zima | Praca tylko w zamkniętym, ciepłym pomieszczeniu (od ok. 10°C), nie na dworze |
| 2026-12-24 | WhatsApp | Przycisk jest, numer 512 290 356 |
| 2026-12-24 | Rower z kartonu | 469 zł z konwersją. Karton zostaje u klienta. Zakres w bloku `#karton` |
| 2026-12-26 | Dojazd w Warszawie | W cenie od 199 zł, mniejsze zamówienia +60 zł |
| 2026-12-26 | Płatność | Po usłudze, BLIK lub przelew, na życzenie faktura. Bez gotówki |

## Otwarte

- WhatsApp: potwierdzić, że działa na numerze 512 290 356.
- „Kierownik punktu": czy podać imię i nazwisko.
- Zdjęcia i film z pracy oraz zdjęcie wykonawcy: brak materiałów. Sekcję dodać dopiero, gdy będą.
- Polityka prywatności: do sprawdzenia przez prawnika.
- Odłożone: woskowanie łańcucha, oferta dla firm (Bike Day), sekcja opinii (tylko prawdziwe).
