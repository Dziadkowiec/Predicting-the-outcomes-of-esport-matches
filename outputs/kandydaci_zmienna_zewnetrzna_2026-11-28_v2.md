# Kandydaci: zmienna zewnętrzna → spółka, wersja 2 (szerszy skan; kapitał 13 tys. zł, ryzyko do 3 tys. zł na transakcję)

Stan na 28.11.2026 (sobota). Dane z zamknięcia 27.11. To analiza, nie porada inwestycyjna.

## Wniosek na start

**Nadal: nie wchodzić teraz.** Skan objął wszystkie 31 spółek z kontraktami na GPW, które mają sensowną płynność. Najlepszy wynik to **5,8 / 10**, poniżej progu 6,5.

Nowe parametry zmieniają wąskie gardło:
- **Przy ryzyku 3 tys. zł prawie każdy płynny kontrakt mieści się w limicie wielkości pozycji.**
- Ograniczeniem stają się teraz **depozyt, dźwignia i ryzyko luki cenowej**, a nie stop.

Dwie tezy mają gotowe **plany warunkowe** (sekcja 6):
- **Orlen LONG**: przecena większa, niż tłumaczy ropa, i większa niż koszt daniny.
- **LPP SHORT**: dopiero po raporcie z 3.12.

Wchodzić tylko po spełnieniu warunków.

### Uwaga o parametrach ryzyka

- 3 tys. zł to **23% kapitału** 13 tys. zł na jedną transakcję. Przy stałym ryzyku 3 tys. trzy stopy z rzędu zabierają 9 tys. (−69%).
- Reguła z promptu, R:R ≥ 2, nadal obowiązuje. **Jeśli celem jest +3 tys. zł, ryzyko na transakcję powinno wynosić ok. 1,5 tys. zł.**
- W planach niżej liczbę kontraktów dobieram tak, żeby **większa z dwóch strat** (strata na stopie albo strata przy luce −8%) nie przekroczyła 3 tys. zł.
- **Jedna pozycja naraz.** Łączny depozyt do ok. 8 tys. zł; reszta zostaje na rozliczenie dzienne.

---

## 1. Skan czynników: 31 spółek

**Metoda:** tygodniowe log-stopy zwrotu. Okres: od 08.2024 dla 12 spółek z poprzedniej wersji, od 07.2025 dla 19 nowych (72 tygodnie). Każdą spółkę regresowałem na WIG oraz na kolejnych czynnikach:
- USD/PLN, EUR/PLN;
- miedź, srebro;
- Brent;
- gaz (Henry Hub; TTF niedostępny);
- S&P 500;
- TBSP (polskie obligacje, czyli proxy stóp).

Jako istotne traktuję czynniki z |t| ≥ 2,5 przy kontroli WIG. „Reszta” to faktyczna zmiana kursu minus zmiana z modelu (WIG i istotne czynniki).

**Ruchy czynników od 18.09 / od 30.10:**

| Czynnik | od 18.09 | od 30.10 |
|---|---|---|
| USD/PLN | +7,2% | +3,4% |
| EUR/PLN | +2,3% | +1,4% |
| Miedź | −19,7% | −16,6% |
| Srebro | −43,5% | −12,8% |
| Brent | −12,8% | −22,0% |
| Gaz (Henry Hub) | +18,4% | +19,0% |
| S&P 500 | −5,5% | −4,1% |
| TBSP | +2,2% | +1,4% |
| WIG | −0,2% | −2,0% |

| Spółka | LOP Z26 | β WIG | Istotne czynniki (β; t) | R² | od 18.09: fakt / reszta | od 30.10: fakt / reszta | Źródło reszty (wiadomości) |
|---|---|---|---|---|---|---|---|
| KGH | 2 080 | 1,55 | **Cu +0,49 (4,7); Ag +0,44 (7,5)** | 0,63 | −28,9% / −7,1 pp | −10,9% / **+0,1 pp** | ruch w 100% wyjaśniony metalami |
| PKN | 2 705 | 0,67 | **Brent +0,35 (6,3)** | 0,35 | −21,4% / **−16,8 pp** | −18,2% / **−9,0 pp** | wyniki 6.11, danina gazowa (13–19.11), odwołanie CFO 25.11 |
| JSW | 4 329 | 0,63 | Brent +0,31 (3,1) | 0,12 | −33,2% / −29,0 pp | −2,0% / +6,4 pp | węgiel koksowy, pożyczka ARP, restrukturyzacja |
| LWB | 392 | −0,42 | Brent +0,32 (3,4) | 0,17 | −1,9% / +2,2 pp | +4,6% / +11,4 pp | kontrakt niepłynny |
| BDX | 1 216 | 1,23 | TBSP +2,41 (2,9) | 0,41 | +9,4% / +4,3 pp | +8,6% / +7,2 pp | czynnik prawdopodobnie przypadkowy |
| KTY | 1 152 | 0,94 | S&P +0,52 (2,7) | 0,44 | +1,1% / +4,1 pp | +2,2% / +5,5 pp | — |
| TEN | 255 | 0,61 | USD/PLN −1,43 (−2,8) | 0,19 | −15,0% / −4,6 pp | −8,1% / −2,6 pp | znak nielogiczny, prawdopodobnie szum; kontrakt niepłynny |
| MBK | 460 | 1,53 | Ag −0,21 (−3,2) | 0,51 | +14,4% / +5,8 pp | −1,0% / −0,2 pp | czynnik prawdopodobnie przypadkowy |
| PKO | 6 566 | 1,50 | — (TBSP nieistotny) | 0,69 | −8,1% / −7,8 pp | −3,6% / −0,7 pp | risk-off, realizacja zysków 20.11 |
| PEO | 2 411 | 1,50 | — | 0,67 | −8,3% / −7,9 pp | −5,6% / −2,7 pp | jw. |
| PZU | 748 | 1,12 | — | 0,56 | −5,1% / −4,9 pp | −4,7% / −2,5 pp | — |
| ALR | 166 | 1,44 | — | 0,56 | +5,2% / +5,5 pp | +3,5% / +6,3 pp | kontrakt niepłynny |
| PGE | 741 | 0,76 | — | 0,12 | +12,5% / **+12,7 pp** | −3,2% / −1,7 pp | wysokie ceny energii 2027 (TGE ok. 580 zł/MWh) [hipoteza] |
| TPE | 1 846 | 0,77 | — | 0,13 | −1,3% / −1,1 pp | −1,6% / −0,1 pp | — |
| ENA | 86 | 0,76 | — | 0,15 | +4,5% / +4,7 pp | −2,5% / −1,0 pp | kontrakt niepłynny |
| LPP | 224 | 1,04 | — (USD/PLN nieistotny) | 0,30 | +15,2% / **+15,4 pp** | +5,0% / +7,1 pp | dane wstępne za III kw. (LFL Sinsay) |
| PCO | 718 | 0,84 | — | 0,14 | +17,7% / +17,9 pp | +1,6% / +3,3 pp | dane wstępne za rok 2026, skup akcji za 400 mln EUR |
| CDR | 8 111 | 0,67 | — (USD/PLN nieistotny) | 0,09 | +15,6% / +15,8 pp | +7,0% / +8,4 pp | szum wokół premiery GTA VI |
| XTB | 1 423 | 1,17 | — | 0,27 | −29,3% / −29,0 pp | −22,0% / **−19,7 pp** | zapowiedź interwencji KNF w CFD (17.11: −15%) |
| ALE | 22 622 | 0,83 | — | 0,18 | +28,8% / +29,0 pp | +11,0% / +12,6 pp | skup akcji, limit ceny podniesiony do 65 zł; podwyżki rekomendacji |
| MDV | 9 367 | 0,87 | — | 0,09 | +42,4% / +42,6 pp | +34,1% / +35,8 pp | wyniki za III kw.; wyciskanie krótkich pozycji (rejestr KNF) |
| ATT | 1 486 | 0,76 | — (TTF niedostępny) | 0,09 | −31,3% / −31,1 pp | −13,9% / −12,4 pp | strata za III kw. (TTF +95% r/r); restrukturyzacja długu; rekord krótkich pozycji |
| OPL | 783 | 0,36 | — | 0,04 | +22,2% / +22,3 pp | +2,6% / +3,3 pp | [nie sprawdzałem] |
| DNP* | 18 964 | 0,58 | — | 0,09 | +4,5% / +4,6 pp | −1,4% / −0,3 pp | — |
| CPS | 17 088 | 0,71 | — | 0,06 | −12,5% / −12,4 pp | +3,1% / +4,5 pp | [nie sprawdzałem] |
| KRU | 529 | 0,75 | — | 0,24 | −18,5% / −18,3 pp | −4,8% / −3,4 pp | krótkie pozycje w rejestrze KNF; kontrakt niepłynny |
| ASB | 472 | 1,13 | — | 0,16 | −10,1% / −9,8 pp | −7,5% / −5,2 pp | — |
| APR | 400 | 1,12 | — | 0,32 | −8,9% / −8,6 pp | −2,9% / −0,7 pp | kontrakt niepłynny |
| ZAB | 194 | 0,49 | — | 0,07 | +1,1% / +1,3 pp | +0,3% / +1,3 pp | wezwanie Couche-Tard po 32 zł, zapisy do 2.12 |
| 11B | 189 | 0,35 | — | 0,04 | −15,6% / −15,6 pp | −11,8% / −11,1 pp | [nie sprawdzałem]; kontrakt niepłynny |
| PKP | 187 | 0,30 | — | 0,02 | −17,5% / −17,5 pp | −4,9% / −4,3 pp | kontrakt niepłynny |

\* Dino: dane skorygowane o split 1:10 z 31.07.2025.

### Co wynika ze skanu (fakty z wyliczeń)

1. **Mocne i logiczne powiązania z czynnikiem zewnętrznym mają tylko dwie spółki: KGHM (miedź, srebro) i Orlen (Brent).** JSW i Bogdanka mają słabszy związek z Brentem, co jest wiarygodne jako wspólny kompleks energetyczny.
2. Wykonałem 31 × 8 = 248 testów. Przy progu |t| ≥ 2,5 kilka trafień jest przypadkowych. BDX–TBSP, KTY–S&P, MBK–srebro i TEN–USD traktuję jako szum.
3. **Kursy walut nie są widoczne w cenach eksporterów i importerów**: LPP, Pepco, CDR, 11B, Auto Partner, Asbis.
4. **Stopy nie są widoczne w bankach.** WIG-banki vs TBSP dziennie: β = 0,01, t = 0,1, N = 599. Teza „CPI/RPP → banki” nie ma potwierdzenia w danych.
5. Duże reszty mają głównie **przyczyny spółkowe**: skupy akcji, wyniki, KNF, wezwanie, restrukturyzacje. To nie są tezy typu „zmienna zewnętrzna”.

---

## 2. Katalizatory z datą (nowe pozycje oznaczone ★)

| Data | Zdarzenie | Spółki |
|---|---|---|
| 29.11 (nd) | OPEC+ (decyzja znana przed poniedziałkową sesją, więc nie da się zająć pozycji przed nią) | PKN, LWB, JSW |
| 30.11 | Szybki szacunek CPI (nowcast 3,2–3,3%) | banki (powiązanie niepotwierdzone) |
| 30.11 (zamknięcie) ★ | Zmiany w indeksach MSCI wchodzą w życie (listy zmian dla Polski nie znalazłem) [do weryfikacji] | — |
| 2.12 ★ | Koniec zapisów w wezwaniu na Żabkę (32 zł, bezwarunkowe), potem wycofanie z giełdy. W nadzwyczajnej zmianie WIG20 pierwszy na liście rezerwowej jest Benefit Systems, drugi XTB [Parkiet; do weryfikacji] | ZAB, (XTB) |
| 2.12 / 3.12 | RPP / konferencja prezesa NBP | banki |
| 3.12 | Raport LPP za III kw. i konferencja | LPP |
| 3.12 ★ | GPW Benchmark ogłasza wyniki rewizji WIG20 (analityk Ipopemy spodziewa się braku zmian) | — |
| początek XII | Rząd: mechanizm cen prądu na 2027 r. | PGE, TPE, ENA |
| XII | Ustawa o zamrożeniu cen gazu (druk 3385, danina 10% od importerów) | PKN |
| 9.12 | Pepco: wyniki za rok obrotowy 2026 | PCO |
| do poł. XII ★ | Grupa Azoty: umowa restrukturyzacyjna z bankami; NWZ 22.12 (dokapitalizowanie Polic) | ATT |
| do końca XII ★ | JSW: umowa restrukturyzacyjna z bankami | JSW |
| ok. 9.12 / 16.12 / 17.12 | FOMC / inflacja bazowa NBP / EBC | rynek |
| 18.12 | Wygaśnięcie serii Z26; kwartalna korekta WIG20 | wszystkie |
| 2. połowa XII | URE: taryfy 2027 (WACC dla dystrybucji stały w latach 2023–2028, więc bez niespodzianki) | PGE, TPE, ENA, PKN |
| bez daty ★ | Pogoda i TTF. Magazyny UE: 70% wobec 82% rok temu (17.11); TTF spadł o ponad 20% w I poł. XI po szczycie powyżej 100 EUR/MWh | ATT (−), PGE |
| bez daty | KNF: interwencja w CFD („w najbliższych miesiącach”) | XTB |
| poza horyzontem | XTB: wyniki wstępne za 2026 (rok temu 29.01) | XTB |

---

## 3. Wielkość pozycji przy 13 tys. zł / 3 tys. zł

**Założenia:**
- stop = 1,5 × ATR(20) kontraktu;
- koszt = 2 × 3 zł prowizji plus spread efektywny (miara Rolla albo mediana zmian między transakcjami);
- ograniczenia: ryzyko ≤ 3 000 zł, łączny depozyt ≤ 8 000 zł, liczba sztuk ≤ 5% średniego wolumenu z 20 sesji, strata przy luce −8% ≤ 3 000 zł.

Depozyt SPAN KDPW_CCP z 27.11.

| Kontrakt | LOP | Śr. wol. 20 | Spread | Depozyt / szt. | Stop / szt. | Maks. szt. | Ryzyko na stopie | Depozyt łącznie | Ekspozycja | Strata przy luce −8% |
|---|---|---|---|---|---|---|---|---|---|---|
| FPKNZ26 (Orlen) | 2 705 | 626 | 0,10% | 1 079 | 733 | **3** | 2 253 | 3 237 | 36,8 tys. | 2 942 |
| FKGHZ26 (KGHM) | 2 080 | 1 437 | ok. 0,05% | 2 979 | 2 024 | **1** | 2 043 | 2 979 | 25,2 tys. | 2 020 |
| FLPP1Z26 (LPP) | 224 | 35 | 0,30% | 3 507 | 955 | **1** | 1 047 | 3 507 | 28,5 tys. | 2 281 |
| FXTBZ26 (XTB) | 1 423 | 228 | 0,19% | 1 723 | 967 | **3** | 2 982 | 5 169 | 33,8 tys. | 2 702 |
| FPGE1Z26 (PGE) | 741 | 104 | 0,24% | 1 959 | 908 | **2** | 1 904 | 3 918 | 31,6 tys. | 2 528 |
| FTPEZ26 (Tauron) | 1 846 | 164 | 0,22% | 1 014 | 454 | **4** | 1 920 | 4 056 | 35,9 tys. | 2 870 |
| FPKOZ26 (PKO) | 6 566 | 500 | 0,07% | 1 001 | 462 | **3** | 1 428 | 3 003 | 33,4 tys. | 2 669 |
| FJSWZ26 (JSW) | 4 329 | 354 | 0,23% | 440 | 187 | **13** | 2 587 | 5 720 | 35,1 tys. | 2 808 |
| FATTZ26 (Azoty) | 1 486 | 106 | 0,42% | 163 | 115 | **5** (płynność) | 635 | 815 | 7,3 tys. | 584 |
| FALEZ26 (Allegro) | 22 622 | 416 | 0,08% | 1 024 | 326 | **5** | 1 685 | 5 120 | 33,2 tys. | 2 660 |
| FDNPZ26 (Dino) | 18 964 | 343 | 0,13% | 532 | 171 | **9** | 1 638 | 4 788 | 34,0 tys. | 2 718 |
| FCDRZ26 (CDR) | 8 111 | 382 | 0,14% | 3 466 | 1 500 | **1** | 1 545 | 3 466 | 27,5 tys. | 2 201 |
| FPCOZ26 (Pepco) | 718 | 118 | 0,31% | 764 | 253 | **5** (płynność) | 1 370 | 3 820 | 25,0 tys. | 1 996 |
| FKRU, FLWB, FTEN, FZAB, F11B, FPKP, FENA | < 530 | ≤ 19 | — | — | — | **0** | — | — | — | — |

**W praktyce przy 3 tys. zł ryzyka ograniczeniem jest luka −8% (ekspozycja ok. 35 tys. zł, czyli dźwignia ok. 2,7x na kapitale), a nie stop.** Siedem kontraktów odpada przez płynność (poniżej 20 sztuk dziennie).

---

## 4. Ranking (skala 1–10, wagi z promptu)

W kolumnie „Ryzyko przeciwne” wyższa ocena oznacza mniejsze ryzyko.

| # | Kandydat | Kier. | Powiązanie 20% | Zaskoczenie 15% | Nie w cenie 15% | Katalizator 15% | Historia 10% | Płynność 15% | Ryzyko przeciwne 10% | **Wynik** |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **Orlen**: Brent β 0,35 + przecena ponad koszt daniny | LONG | 7 | 4 | 6 | 5 | 5 | 8 | 4 | **5,8** |
| 2 | **LPP**: USD/PLN → marża brutto (3.12) | SHORT | 7 | 5 | 6 | 8 | 2 | 5 | 5 | **5,7** |
| 3 | KGHM: miedź i srebro w PLN | LONG | 9 | 4 | 3 | 3 | 7 | 8 | 4 | **5,6** |
| 4 | XTB: zmienność w IV kw. vs KNF | LONG | 7 | 6 | 7 | 3 | 4 | 7 | 3 | **5,6** |
| 5 | PGE: mechanizm cen prądu 2027 | SHORT | 5 | 6 | 7 | 6 | 2 | 6 | 4 | **5,4** |
| 6 | PKO / banki: stopy | brak | 3 | 5 | 4 | 8 | 1 | 9 | 5 | **5,1** |
| 7 | Grupa Azoty: TTF + umowa z bankami | LONG | 8 | 5 | 6 | 4 | 2 | 4 | 3 | **5,0** |
| 8 | JSW: węgiel / energia + umowa z bankami | ? | 5 | 5 | 5 | 4 | 4 | 8 | 2 | **4,9** |
| 9 | Pepco: kurs walut (9.12) | ? | 3 | 4 | 4 | 8 | 2 | 7 | 5 | **4,8** |
| — | CDR, 11B, TEN (USD/PLN) | LONG | 3 | 3 | 4 | 2 | 1 | 5 | 5 | ok. 3,3 |
| — | ALE, MDV, OPL, DNP, CPS, BDX, KTY, PZU, KRU, ASB, APR, MBK, ALR, LWB, ZAB, PKP | — | brak zmiennej zewnętrznej z datą albo kontrakt niepłynny | | | | | | | odrzucone |

**Żaden kandydat nie przekracza 6,5. Warunki wejścia (R:R ≥ 2 po kosztach, płynność, datowany katalizator, teza nie w cenie) nie są spełnione naraz, więc teraz: nie wchodzić.**

---

## 5. Krótko o nowych kandydatach

- **Orlen.** Brent spadł o 22% od 30.10, co przy β 0,35 tłumaczy ok. −9% kursu. Orlen spadł o 18% (od szczytu 164 zł o 25%), więc reszta wynosi −9 pp, czyli ok. −13 mld zł kapitalizacji.
  - Danina to szacunkowo 3–4 mld zł na 2027 r. (2–3% kapitalizacji, ok. 15–20% rocznego zysku netto przy ok. 5,6 mld zł zysku w III kw.).
  - Rynek wycenia więc więcej niż jeden rok daniny. Może to być ryzyko polityczne (rok wyborczy, odwołany CFO, podatek od nadmiarowych zysków na Litwie) albo przesada.
  - **Najsłabsze ogniwo:** brak pozytywnego katalizatora z datą, który zmieni zdanie rynku. Uchwalenie ustawy jest oczekiwane.
- **XTB.** Zmienność w IV kw. była skrajna: srebro −60% od szczytu, miedź −14% w miesiąc, ropa −20%, wyprzedaż w AI. To powinno przełożyć się na wysokie przychody (I kw. 2026: rekord 535 mln zł przy zmienności surowców). Ale wyniki będą ok. końca stycznia (poza horyzontem), a interwencja KNF może zostać opublikowana w każdej chwili. **Obserwować, nie wchodzić.**
- **Grupa Azoty.** Najsilniejsza ekspozycja fundamentalna na GPW (gaz to główny koszt), ale nie mam danych TTF do testu.
  - Katalizatorem z datą jest umowa z bankami do połowy grudnia, czyli zdarzenie spółkowe.
  - Rekord krótkich pozycji w rejestrze KNF daje ryzyko wyciskania shortów.
  - Kontrakt pozwala na maks. 5 sztuk, czyli ok. 7 tys. zł ekspozycji.
  - Zimny grudzień przy magazynach 70% to ryzyko przeciwne.
- **Żabka / WIG20.** Wezwanie po 32 zł jest prawie zarbitrażowane (kontrakt Z26 31,66). Benefit Systems, kandydat do WIG20, nie ma kontraktu. XTB jest drugi na liście. Pomijam.
- **Tauron / Enea (WACC).** Stopa zwrotu dla dystrybucji jest stała w latach 2023–2028, więc grudniowe taryfy dystrybucyjne nie dają niespodzianki od strony WACC.

---

## 6. Plany warunkowe (nie rekomendacje; wchodzić tylko po spełnieniu warunków)

### A. Orlen LONG: FPKNZ26 (kurs 122,57; minimum 25.11: 114,78)

**Warunki (wszystkie):**
1. Sejm uchwala ustawę gazową bez zaostrzenia daniny: bez wyższej stawki i bez przedłużenia poza 2027 r.
2. Brent po OPEC+ nie robi nowego minimum (ok. 88 USD z listopada).
3. Kurs cofa się do strefy wejścia i nie zamyka się poniżej 114,8.

| Parametr | Wartość |
|---|---|
| Strefa wejścia | **117,5–119,5** (przy wejściu bez korekty, np. 123–124, R:R spada poniżej 2, więc nie gonić) |
| Stop | **113,9** (pod minimum 114,78) |
| TP1 | **129,5** (luka i opór z 18–19.11) |
| TP2 | **138** (konsolidacja z początku listopada) |
| Ryzyko / szt. (wejście 118,5) | 460 zł + 18 zł koszt = **478 zł** |
| R:R po kosztach | TP1 **2,3**; TP2 **4,0** |
| Wielkość | **3 szt.**: ryzyko ok. **1,43 tys. zł**, depozyt 3,24 tys. zł, ekspozycja ok. 35,6 tys. zł, strata przy luce −8% ok. **2,8 tys. zł** |
| Realizacja | 2 szt. na TP1, 1 szt. na TP2 (łącznie ok. +4,15 tys. zł przy ryzyku 1,43 tys., czyli R:R ok. 2,9) |
| Alternatywa bez dźwigni | ok. 100 akcji (11,9 tys. zł). Ryzyko do stopu ok. 460 zł, na TP2 ok. +1,95 tys. zł |
| Stop czasowy | **16.12** (2 sesje przed wygaśnięciem Z26). Rolować na H27 tylko przy nienaruszonej tezie, a FPKNH27 jest płytki (LOP 84) |
| Co unieważnia | zamknięcie poniżej 113,9; zaostrzenie daniny; nowe obciążenia (Litwa, akcyza); Brent poniżej ok. 85 USD (spadek Brentu o 10% to ok. −4,3 zł na kursie, czyli prawie odległość do stopu) |

**Ryzyka:**
1. Polityczne: państwowa spółka w roku wyborczym, wymiana zarządu.
2. Dalszy spadek ropy (podaż OPEC+).
3. Luki przez geopolitykę (Hormuz).
4. Ogólny risk-off.
5. Brak katalizatora z datą.

### B. LPP SHORT: FLPP1Z26 (mnożnik 1,02; kurs 27 950; szczyt 29 025 z 13.11)

**Warunki (wszystkie):**
1. Na raporcie i konferencji 3.12 zarząd potwierdza spadek marży brutto r/r w IV kw. o co najmniej 1 pp z powodu USD.
2. Kurs mimo to **rośnie** do strefy wejścia. To byłby dowód, że rynek ignoruje zmienną.
3. USD/PLN co najmniej 4,00.

**Nie wchodzić przed raportem** (zdarzenie zero-jedynkowe). Jeśli kurs spadnie od razu, nie gonić.

| Parametr | Wartość |
|---|---|
| Strefa wejścia | **28 600–28 900** |
| Stop | **29 300** (nad szczytem) |
| TP1 | **27 000** |
| TP2 | **25 900** (minimum z 4.11, sprzed danych wstępnych) |
| Ryzyko / szt. (wejście 28 750) | 550 pkt × 1,02 = 561 zł + ok. 94 zł koszt = **ok. 655 zł** |
| R:R po kosztach | TP1 **2,6**; TP2 **4,3** |
| Wielkość | **1 szt.** (płynność 35 szt. dziennie; przy 2 szt. strata przy luce −8% przekracza 3 tys. zł). Depozyt 3,5 tys. zł, strata przy luce −8% ok. 2,3 tys. zł |
| Stop czasowy | 16.12; rolowanie na H27 jest płytkie |
| Co unieważnia | zamknięcie powyżej 29 300; zarząd wykazuje zabezpieczenia walutowe lub podwyżki cen kompensujące USD |

**Ryzyka:**
1. Silny LFL i dobry grudzień.
2. Trend wzrostowy (+54% od czerwca).
3. Wyciskanie krótkich pozycji.
4. Poślizg na stopie przy niskiej płynności.
5. Historia nie potwierdza wpływu USD/PLN na kurs LPP (β nieistotne).

**Korelacja planów A i B:** Orlen LONG i LPP SHORT częściowo się znoszą względem rynku. Razem dają ok. 2,1 tys. zł ryzyka na stopach, czyli mieszczą się w 3 tys. zł. Przy wspólnej luce rynkowej −8% strata wyniosłaby ok. 2,8 tys. zł na Orlenie, częściowo równoważona zyskiem na LPP.

### Tylko obserwacja

- **PGE SHORT.** Wejście po komunikacie rządu tylko wtedy, gdy zamrożenie będzie finansowane daniną lub odpisem od wytwórców, a kurs w dniu komunikatu spadnie mniej niż 3%. Przy obecnych poziomach (stop nad 16,80, TP 14,8 / 14,0) R:R wynosi tylko 1–1,7, więc warunek R:R ≥ 2 nie jest spełniony.
- **XTB LONG.** Dopiero po publikacji szczegółów interwencji KNF, jeśli okażą się łagodniejsze niż obawy. Poziomy: stop pod 104,5 (minimum 18.11), cele 128 i 139 (luka z 17.11).

---

## Źródła (nowe w tej wersji)

- Notowania, LOP, transakcje, wiadomości: biznesradar.pl (w tym `/notowania-historyczne/BRENT-OIL-ROPA-BRENT`, `/TBSPIndex`, `/SP-500-FUTURES`, `/NATURAL-GAS-GAZ-ZIEMNY`, `/WIGBANKI`, `/WIGENERG` oraz 19 nowych spółek i ich kontraktów)
- Depozyty: KDPW_CCP `RPNJE_ZRS.xml` (27.11.2026)
- Orlen, wyniki za III kw.: [petrol24](https://www.petrol24.pl/4433/wyniki-orlen-za-iii-kwartal-2026-148-mld-zl-ebitda-lifo-i-miliardowe-inwestycje-w-energetyke/), [Rankia](https://rankia.pl/akcje-orlenu-po-spadku-o-22-kurs-128-zl-dywidenda-i-strategia-2035/); danina: [rp.pl](https://energia.rp.pl/gaz/art45472101-nowy-podatek-uderzy-w-orlen-rzad-chce-za-te-pieniadze-zamrozic-ceny-gazu), [kurier365](https://opinie.kurier365.pl/zamrozenie-cen-gazu-2027-danina-druk-3385/); rekomendacje: [bankier, DM BOŚ](https://www.bankier.pl/wiadomosc/DM-BOS-podniosl-wycene-akcji-Orlenu-do-190-zl-9230019.html)
- Żabka, wezwanie: [stockwatch](https://www.stockwatch.pl/wiadomosci/wezwanie-akcje-zabka-couche-tard-32-zl-zapisy-2-grudnia,akcje,385124), [bankier](https://www.bankier.pl/wiadomosc/Cena-32-zl-za-akcje-Zabki-w-wezwaniu-jest-ostateczna-i-nie-zostanie-podwyzszona-Alimentation-Couche-Tard-9234632.html); WIG20: [Parkiet](https://www.parkiet.com/firmy/art45105791-jednak-nie-xtb-jest-inny-faworyt-do-wig20), [strefainwestorow](https://strefainwestorow.pl/wywiady/ipopema-marcin-sulewski-zmiany-wig20)
- MSCI XI 2026: [Investing.com](https://pl.investing.com/news/company-news/msci-oglasza-zmiany-w-przegladzie-indeksow-na-listopad-2026-93CH-1649004)
- JSW: [wnp](https://www.wnp.pl/energia/w-jsw-cos-drgnelo-ale-to-nie-koniec-walki-o-przetrwanie-najblizsze-tygodnie-beda-kluczowe,1124287.html), [bankier](https://www.bankier.pl/wiadomosc/JSW-tnie-koszty-sprzedaje-drozszy-wegiel-i-korzysta-z-ogromnej-pomocy-publicznej-9234879.html)
- Grupa Azoty: [money.pl](https://www.money.pl/biznes/polski-gigant-odkryl-finansowe-karty-strata-netto-urosla-do-ok-1-14-mld-zl-7352784992598016a.html), wiadomości biznesradar (umowa z bankami do poł. XII, rejestr krótkiej sprzedaży)
- TTF i magazyny: [gmk.center](https://gmk.center/en/news/european-gas-prices-remain-volatile-in-the-first-half-of-november/), [S&P Global](https://www.spglobal.com/energy/en/news-research/latest-news/natural-gas/102826-european-gas-price-tops-100mwh-intraday-ice)
- WACC dla dystrybucji: [URE](https://www.ure.gov.pl/pl/urzad/informacje-ogolne/aktualnosci/11911,Prezes-URE-opublikowal-zasady-okreslania-wskaznika-WACC-dla-operatorow-systemow-.html)
- Modivo: [comparic](https://comparic.pl/modivo-w-2-dni-115-w-gore-jutro-wielki-test-czy-szacunkowe-wyniki-moga-pozytywnie-zaskoczyc/); Pepco: [superbiz](https://superbiz.se.pl/firma/pepco-group-podnosi-prognozy-oglasza-skup-akcji-za-400-mln-euro-aa-MUk7-528J-Yth2.html)
- Pozostałe źródła jak w wersji 1 (`kandydaci_zmienna_zewnetrzna_2026-11-28.md`)
