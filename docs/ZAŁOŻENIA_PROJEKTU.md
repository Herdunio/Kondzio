# Kondzio — założenia projektu, podsumowanie i kierunki rozwoju

**Status dokumentu:** baza projektowa do dalszych prac  
**Konfiguracja bazowa:** wariant A  
**Charakter dokumentu:** zapis ustaleń roboczych; nie jest to zatwierdzona dokumentacja wykonawcza ani kompletna specyfikacja bezpieczeństwa.

---

## 1. Cel projektu

Zaprojektowanie aktywnie zarządzanego bufora zasilania do samochodowego systemu car audio.

Urządzenie ma być kompletnym modułem toru zasilania, a nie tylko bankiem kondensatorów. Oprócz magazynowania energii projekt obejmuje kontrolowane dołączanie banku, pomiar prądu i napięć, nadzór temperatury, diagnostykę oraz zabezpieczenia sprzętowe i programowe.

Docelowy charakter produktu:
- urządzenie do instalacji w samochodzie osobowym, w standardowej instalacji 12 V;
- przeznaczenie przede wszystkim do zasilania systemów przednich / DSP — limit użytkowy 40 A;
- kontrolowane zachowanie przy przeciążeniu, błędach instalacji i stanach awaryjnych;
- konstrukcja możliwa do zweryfikowania pomiarami i udokumentowania.

Nie zakłada się, że samo zwiększenie pojemności kondensatorów jest głównym celem projektu.

## 2. Zakres i konfiguracja bazowa

### 2.1. Wariant A — jedyny aktywny wariant

Bank:
- 24 × Rubycon **25MXG22000MEFCSN30X35**;
- pojemność pojedynczego kondensatora: 22 000 µF;
- napięcie znamionowe: 25 V;
- pojemność nominalna banku: **528 000 µF = 0,528 F**;
- tolerancja pojemności do uwzględnienia w obliczeniach: typowo ±20% — potwierdzić w aktualnej dokumentacji konkretnego producenta i serii.

Wszystkie alternatywne banki, w tym konfiguracje oparte o kondensatory 47 000 µF, są na tym etapie wyłącznie rozważaniami. Nie są częścią aktywnego projektu i nie mogą zmieniać założeń wariantu A bez jawnej decyzji.

### 2.2. Instalacja samochodowa

- instalacja nominalna: 12 V;
- napięcie ładowania podczas pracy alternatora przyjęte do obliczeń roboczych: około 14,4 V;
- przewód wejściowy przyjęty do analiz: 35 mm², długość 5 m;
- projekt dotyczy typowej instalacji samochodu osobowego z działającym ograniczaniem przepięć. Nie deklaruje się odporności na każdy możliwy, nieograniczony stan load dump.

Napięcie 14,4 V jest wartością roboczą, a nie pełnym opisem wszystkich stanów elektrycznych instalacji pojazdu. Należy uwzględnić przepięcia, spadki napięcia, odwrotną polaryzację i zakłócenia.

## 3. Funkcjonalność docelowa

### 3.1. Tor zasilania

Urządzenie powinno zapewnić:
- ochronę przed odwrotną polaryzacją;
- kontrolowane dołączanie banku kondensatorów;
- ograniczenie prądu udarowego podczas ładowania wstępnego;
- główny tor zasilania załączany po wyrównaniu napięć;
- pomiar napięcia wejściowego i napięcia banku;
- sprzętowe odłączenie w sytuacjach niebezpiecznych.

### 3.2. Precharge

Założona sekwencja:
1. Sygnał uruchomienia inicjuje procedurę.
2. Główny tor QMAIN pozostaje wyłączony.
3. Bank ładowany jest przez osobny tor QPRE z rezystorem ograniczającym.
4. Układ mierzy różnicę napięć VIN–VBUF.
5. Po osiągnięciu ustalonego progu różnicy napięć sterownik załącza QMAIN.
6. Układ potwierdza przejęcie prądu przez tor główny i wyłącza tor precharge.
7. Brak osiągnięcia warunków w określonym czasie powoduje błąd i bezpieczne przerwanie procedury.

Wartość 0,5 V jest dotychczasowym progiem roboczym do dalszej weryfikacji, nie zatwierdzonym parametrem końcowym. Nie wolno opierać procedury wyłącznie na stałym opóźnieniu czasowym.

### 3.3. Pomiar prądu i limity

Limit użytkowy:
- **40 A** — deklarowany limit użytkowy urządzenia dla przewidzianego zastosowania.

Polityka przeciążenia zapisana jako założenie firmware:
- monitorowanie prądu powyżej 50 A;
- sumowanie czasu przekroczenia 50 A w ruchomym oknie 10 minut;
- po przekroczeniu łącznie 60 sekund powyżej 50 A — wyłączenie i zatrzaśnięcie błędu;
- skasowanie zatrzaśniętego błędu wymaga interwencji instalatora / serwisu.

Do dopracowania: dokładna definicja okna ruchomego, częstotliwość próbkowania, filtracja, histereza, tolerancje pomiarowe, zachowanie po zaniku zasilania i warunki resetu.

Limit 40 A jest limitem użytkowym, a próg 50 A należy do polityki przeciążeniowej. Nie są to automatycznie wartości progów szybkiego sprzętowego zabezpieczenia zwarciowego.

### 3.4. Diagnostyka i monitoring

Planowany mikrokontroler:
- **STM32G474**.

Monitorowane wielkości:
- napięcie wejściowe;
- napięcie banku;
- prąd toru zasilania;
- temperatury sekcji MOSFET;
- temperatura płyty aluminiowej;
- opcjonalnie temperatury w wybranych obszarach banku kondensatorów.

Docelowo: rejestracja zdarzeń, diagnostyka stanów awaryjnych i czytelna sygnalizacja stanu urządzenia.

## 4. Wstępnie wskazane komponenty

Poniższe pozycje są kandydatami projektowymi. Nie należy traktować ich jako zamkniętego BOM-u ani jako potwierdzenia, że układ spełnia wymagania.

| Funkcja | Kandydat | Status / uwagi |
|---|---|---|
| Kondensatory | Rubycon 25MXG22000MEFCSN30X35 | Konfiguracja wariantu A |
| MCU | STM32G474 | Kandydat |
| Pomiar prądu | INA240A1-Q1 | Kandydat, wzmocnienie 20 V/V |
| Rezystor pomiarowy | Bourns CSS2H-2512R-L500F, 0,5 mΩ | Kandydat; zweryfikować kartę katalogową i warunki termiczne |
| Sterowanie MOSFET / ochrona wejścia | LM74800-Q1 | Kandydat do toru back-to-back i ochrony przed odwrotną polaryzacją |
| MOSFET toru głównego | Infineon IPB017N10N5LF | Kandydat; sprawdzić SOA, termikę, sterowanie i współdzielenie prądu |
| Czujniki temperatury | TMP235AQDBZRQ1 | Kandydat; potwierdzić aktualny status i parametry |
| Czujniki dodatkowe | NTC | Kandydat; liczba i rozmieszczenie do ustalenia |
| Izolacja termiczna i elektryczna | płytki AlN | Kierunek konstrukcyjny; dobrać grubość, wymiary, wytrzymałość dielektryczną i parametry cieplne |

### 4.1. Pomiar prądu

Wstępnie rozważany shunt 0,5 mΩ:
- przy 40 A: spadek 20 mV, moc 0,8 W;
- przy 50 A: spadek 25 mV, moc 1,25 W.

INA240A1-Q1 ma służyć do pomiaru i diagnostyki. Nie może być jedynym elementem realizującym ochronę nadprądową.

### 4.2. MOSFET-y

Rozważana topologia: cztery MOSFET-y w torze głównym, tj. dwie równoległe gałęzie po dwa tranzystory połączone back-to-back.

To założenie do analizy, nie zatwierdzona topologia wykonawcza. Konieczne są obliczenia:
- podziału prądu między gałęzie;
- strat przewodzenia w temperaturze roboczej;
- warunków SOA podczas przełączania;
- sterowania bramek i odporności na oscylacje;
- chłodzenia oraz izolacji elektrycznej radiatora / płyty.

Nie wolno zakładać, że równoległe MOSFET-y automatycznie dzielą prąd idealnie.

## 5. Precharge — obliczenia robocze

Dotychczas rozważany układ rezystorów:
- dwa rezystory 1,5 Ω połączone równolegle;
- rezystancja zastępcza: 0,75 Ω.

Dla 14,4 V i 0,75 Ω:
- prąd początkowy idealny: 19,2 A;
- moc początkowa całego toru rezystorowego: około 276,5 W;
- stała czasowa RC dla 0,528 F: około 0,396 s;
- czas dojścia do 95% napięcia w modelu RC: około 1,19 s.

Energia banku przy 14,4 V:
- E = ½CV²;
- dla 0,528 F: około **54,7 J**.

To obliczenia idealizowane. Dobór rezystorów wymaga sprawdzenia energii impulsu, charakterystyki przeciążeniowej, temperatury, powtarzalności cykli i rzeczywistego podziału energii. Wartość mocy znamionowej ciągłej nie wystarcza do potwierdzenia przydatności rezystora.

## 6. Zabezpieczenia wejściowe — wariant A

Zatwierdzony kierunek architektury:
- ochrona przed odwrotną polaryzacją;
- OVP — ochrona przed nadmiernym napięciem;
- UVLO — blokada przy zbyt niskim napięciu;
- TVS / ograniczanie przepięć;
- sterowanie ochroną wejścia z wykorzystaniem rozważanego LM74800-Q1.

Zakres odporności: typowa instalacja samochodu osobowego z działającym ograniczaniem przepięć. Nie deklaruje się odporności na każdy nieograniczony impuls load dump.

Do ustalenia pozostają: progi OVP i UVLO, histereza, dobór TVS, energia impulsu, koordynacja z MOSFET-ami oraz testy odporności.

## 7. Konstrukcja mechaniczna i termika

Założenia:
- płyta aluminiowa jako element konstrukcyjny i cieplny;
- płyta elektrycznie odizolowana od obwodu oraz nadwozia samochodu;
- PCB montowana na dystansach;
- izolatory AlN rozważane w miejscach wymagających przewodzenia ciepła przy zachowaniu izolacji elektrycznej;
- pomiar temperatury w pobliżu sekcji MOSFET i na płycie;
- dodatkowe punkty pomiarowe przy kondensatorach zostaną ustalone na podstawie analizy termicznej.

Czujnik powierzchniowy nie mierzy bezpośrednio temperatury rdzenia kondensatora. Rozmieszczenie czujników powinno wynikać z mapy przewidywanych strat i pomiarów prototypu.

## 8. Rozładowanie banku

Wymaganie użytkowe: rozładowanie ma być wyraźnie szybsze niż około minuta. Wcześniej rozważane wartości rezystorów 45–47 Ω nie są zatwierdzone.

Docelowy czas rozładowania pozostaje do ustalenia. Projekt powinien uwzględniać:
- osobną gałąź rozładowania;
- element przełączający o odpowiedniej wytrzymałości;
- rezystor lub inny odbiornik o potwierdzonej energii impulsu;
- niezależny pomiar napięcia banku;
- sygnalizację stanu rozładowania;
- zabezpieczenie przed przypadkowym załączeniem i przegrzaniem.

Wskaźnik LED nie może być traktowany jako dowód, że napięcie banku spadło do bezpiecznego poziomu.

## 9. REMOTE / ACC — logika do zatwierdzenia

Rozważana, ale niezatwierdzona logika:
- REMOTE aktywny: uruchomienie bufora;
- ACC aktywny, REMOTE nieaktywny: elektronika w stanie czuwania, główny tor mocy wyłączony;
- REMOTE i ACC nieaktywne: wyłączenie bufora i rozpoczęcie procedury rozładowania banku.

Wymaga jawnego zatwierdzenia oraz analizy zachowania przy krótkich zanikach sygnałów i ponownym uruchomieniu.

## 10. Pomiary w samochodzie

Planowane jest wykonanie pomiarów rzeczywistej instalacji podczas odtwarzania muzyki, z użyciem przyrządu Keysight.

Przed przygotowaniem procedury pomiarowej trzeba znać dokładny model przyrządu i dostępne sondy. Zakres pomiarów:
- napięcie przy akumulatorze;
- napięcie przy wzmacniaczu / punkcie zasilania;
- wolniejsze spadki napięcia;
- tętnienia i krótkie zapady;
- w miarę dostępności — prąd w tym samym czasie.

Należy dobrać sondy i sposób podłączenia odpowiedni do instalacji samochodowej. Nie wolno zakładać, że każdy przyrząd Keysight jest oscyloskopem ani że standardowa sonda nadaje się do każdego pomiaru w pojeździe.

## 11. Zasady bezpieczeństwa i walidacji

1. Firmware nie jest jedyną linią ochrony.
2. Szybkie zabezpieczenie nadprądowe ma być sprzętowe, niezależne od MCU, z odpowiednim zatrzaskiem błędu.
3. Należy przeanalizować zwarcie, odwrotną polaryzację, przepięcie, podnapięcie, przegrzanie, awarię czujnika, zablokowany MOSFET i błędną sekwencję sterowania.
4. Każdy element mocy wymaga weryfikacji SOA, strat i temperatury w rzeczywistych warunkach.
5. Parametry graniczne muszą mieć tolerancje i marginesy.
6. Prototyp należy testować etapami: zasilacz laboratoryjny z ograniczeniem prądu, obciążenie kontrolowane, testy termiczne, testy stanów awaryjnych, a dopiero później instalacja w samochodzie.

## 12. Najważniejsze kwestie otwarte

| Priorytet | Temat | Co trzeba ustalić |
|---|---|---|
| Krytyczny | Ochrona sprzętowa | Próg, czas reakcji, topologia komparatora i zatrzasku |
| Krytyczny | OVP / UVLO / TVS | Progi, histereza, konkretne komponenty i odporność impulsowa |
| Krytyczny | MOSFET-y | Ostateczna topologia, SOA, termika, sterowanie |
| Wysoki | Precharge | Dobór rezystorów impulsowych, QPRE, warunek zakończenia i timeout |
| Wysoki | Rozładowanie | Wymagany czas, moc i energia elementu rozładowującego |
| Wysoki | Pomiar prądu | Weryfikacja shuntu, filtracja, kalibracja i diagnostyka |
| Wysoki | REMOTE / ACC | Zatwierdzenie logiki i przypadków brzegowych |
| Wysoki | Termika | Rozmieszczenie czujników, AlN, docisk i odprowadzanie ciepła |
| Średni | Interfejs użytkownika | Sposób sygnalizacji, diagnostyka, ewentualny wyświetlacz / USB / CAN |
| Średni | Obudowa | Wymiary, mocowanie, ochrona mechaniczna i środowiskowa |

## 13. Plan dalszego rozwoju

Proponowana kolejność prac:

1. **Zamknięcie wymagań elektrycznych** — napięcia, limity, stany pracy, zachowanie przy błędach.
2. **Schemat blokowy i architektura toru mocy** — wejście, ochrona, precharge, QMAIN, bank, rozładowanie.
3. **Obliczenia toru mocy** — MOSFET-y, shunt, straty, termika, ścieżki i szyny prądowe.
4. **Projekt zabezpieczeń sprzętowych** — niezależny OCP, OVP, UVLO, temperatura i zatrzaski.
5. **Projekt precharge i discharge** — dobór elementów na podstawie energii i charakterystyk impulsowych.
6. **Architektura firmware STM32G474** — maszyna stanów, pomiary, diagnostyka, logika przeciążenia.
7. **Projekt PCB i mechaniki** — rozmieszczenie, prądy, powroty pomiarowe, izolacja, chłodzenie.
8. **Prototyp i walidacja** — pomiary laboratoryjne, termiczne i testy awaryjne.
9. **Walidacja w samochodzie** — pomiary rzeczywistej instalacji i porównanie przed/po.
10. **Dokumentacja końcowa i komunikacja produktu** — dopiero na podstawie potwierdzonych wyników.

## 14. Pozycjonowanie względem gotowych kondensatorów car audio

W toku rozmowy pojawił się produkt ZAPCO HB CB10F, komunikowany przez producenta głównie przez pojemność 10 F. Nie przeprowadzono pełnego porównania technicznego ani weryfikacji jego wnętrza.

Ważne rozróżnienie projektowe:
- pojemność banku jest tylko jednym z parametrów;
- Kondzio ma być projektowany jako zarządzany moduł toru zasilania;
- nie wolno twierdzić, że konkurencyjny produkt nie ma określonych funkcji, jeśli nie ma na to potwierdzenia;
- nie należy porównywać produktów wyłącznie po faradach ani deklarować przewagi bez pomiarów.

Cena zauważonego produktu w polskiej ofercie: około 3400 zł — informacja orientacyjna z obserwacji użytkownika, nie zweryfikowana analiza rynku.

## 15. Rejestr decyzji

### Ustalone
- Aktywny jest wyłącznie wariant A.
- Bank: 24 × Rubycon 22 000 µF / 25 V, nominalnie 0,528 F.
- Instalacja docelowa: samochód osobowy, system 12 V; 14,4 V jako roboczy punkt obliczeniowy.
- Przewód wejściowy do analiz: 35 mm², 5 m.
- Limit użytkowy: 40 A.
- Polityka przeciążenia firmware: >50 A przez łącznie 60 s w ruchomym oknie 10 min powoduje zatrzaśnięte wyłączenie wymagające resetu serwisowego.
- STM32G474 jako planowany MCU.
- Ochrona sprzętowa ma działać niezależnie od MCU.
- Marketing i deklaracje osiągów dopiero po zakończeniu walidacji.

### Kandydaci / kierunki, nie zatwierdzony BOM
- INA240A1-Q1;
- Bourns CSS2H-2512R-L500F;
- LM74800-Q1;
- Infineon IPB017N10N5LF;
- TMP235AQDBZRQ1;
- izolatory AlN;
- cztery MOSFET-y w układzie dwóch gałęzi back-to-back.

### Otwarte
- progi OVP / UVLO i dobór TVS;
- finalna topologia oraz dobór MOSFET-ów;
- sprzętowe OCP i jego charakterystyka;
- finalny układ precharge i parametry rezystorów;
- czas i układ rozładowania;
- zatwierdzenie logiki REMOTE / ACC;
- rozmieszczenie czujników temperatury;
- mechanika i obudowa;
- interfejs diagnostyczny;
- pomiary instalacji samochodowej.

### Aktualizacja statusu — 2026-12-31

- Wykonano weryfikację katalogową Rubycon MXG, IPB017N10N5LF, LM74800-Q1, LM5069 i INA240A1-Q1 oraz obliczenia banku, precharge, SOA QPRE i strat QMAIN.
- Odrzucono użycie pojedynczego IPB017N10N5LF jako liniowego QPRE ograniczającego prąd ładowania do około 40 A.
- Ustalono, że QPRE powinien być pełni załączonym przełącznikiem za kwalifikowanym rezystorem impulsowym albo wymagać nowej, pełnej analizy SOA.
- Ustalono, że LM74800-Q1 i LM5069 nie mogą współdzielić sterowania jednej bramki.
- Ustalono, że INA240A1-Q1 jest pomiarem diagnostycznym, a sprzętowe OCP musi być niezależne od INA, STM32 i firmware.
- Weryfikacja nie zamyka BOM ani PCB. Szczegółowy rejestr wykonanych prac znajduje się w [rejestrze postępu](POSTEP_PRAC.md).

**Podpis wpisu:** Manus AI
**Data:** 2026-12-31

---

**Reguła aktualizacji:** każdą nową decyzję należy dopisać do rejestru decyzji i oznaczyć jako ustaloną, kandydacką albo otwartą. Zmiana zatwierdzonego założenia wymaga jawnego odnotowania, co zostało zmienione i dlaczego.
