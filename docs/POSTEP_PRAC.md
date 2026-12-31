# Kondzio — rejestr postępu prac

**Ostatnia aktualizacja:** 2026-12-31  
**Autor wpisu:** Manus AI  
**Status:** projekt inżynierski / prototyp; brak zatwierdzenia do wykonania produkcyjnego

## Wykonane

### Konfiguracja bazowa

- Ustalono wariant A jako aktywną konfigurację projektu.
- Przyjęto bank 24 × Rubycon MXG 22 000 µF / 25 V, nominalnie 0,528 F.
- Uwzględniono płytę aluminiową 8 mm jako potencjalny element odprowadzania ciepła.
- Przyjęto osobną PCB sterująco-mocy o maksymalnym obrysie 50 × 90 mm.
- Ustalono zewnętrzne szyny BUS+ i BUS− około 2 × 10 mm oraz dwa terminale M6 przy krawędzi PCB.

### Dokumentacja i model KiCad

- Wygenerowano natywny projekt KiCad zawierający `.kicad_pro`, `.kicad_sch` i `.kicad_pcb`.
- Dodano lokalne biblioteki symboli oraz tabelę `sym-lib-table`.
- Przygotowano wstępny obrys PCB 50 × 90 mm, cztery narożne otwory montażowe, terminale BUS+ / BUS− i strefy rozmieszczenia elementów.
- Schemat zawiera bank kondensatorów, sekcję precharge, tor główny, pomiar prądu, MCU i planowane zabezpieczenia.
- Projekt KiCad jest oznaczony jako prototyp inżynierski, a nie jako plik produkcyjny.

### Weryfikacja komponentów i architektury

- Zweryfikowano dokumentację Rubycon MXG, Infineon IPB017N10N5LF oraz układów TI LM7480-Q1, LM5069 i INA240-Q1.
- Potwierdzono obliczenia banku: 54,74 J przy 14,4 V oraz około 165 J przy 25 V dla nominalnej pojemności.
- Zweryfikowano model RC dla RPRE 1,5 Ω i 0,36 Ω.
- Wykazano, że liniowa praca pojedynczego IPB017N10N5LF jako QPRE ograniczającego 40 A nie ma potwierdzonego marginesu SOA i nie może zostać zatwierdzona.
- Wykazano, że bocznik 0,3 mΩ nie ustawia limitu 40 A w LM5069; przy progu typowym 55 mV dawałby około 183 A.
- Ustalono, że INA240A1-Q1 może służyć do diagnostycznego pomiaru prądu, ale nie może być jedynym sprzętowym OCP.
- Ustalono, że LM74800-Q1 i LM5069 nie powinny sterować wspólnie jednej bramki.
- Zarekomendowano cztery gałęzie QMAIN jako punkt dalszej analizy zamiast trzech, z koniecznością pomiaru rzeczywistego podziału prądu.
- Wskazano konieczność niezależnego sprzętowego OCP/latch, OTP, OVP, UVLO, discharge i fail-safe gate-off.

## Aktualny werdykt

Projekt **nie jest zatwierdzony do wykonania ani zamówienia BOM**. Dalsze prace powinny przyjąć następujący kierunek:

1. QPRE jako w pełni załączony przełącznik za kwalifikowanym rezystorem impulsowym, a nie pojedynczy liniowy limiter 40 A.
2. Dokładny wariant `LM74800-Q1` zamiast ogólnego oznaczenia LM7480-Q1.
3. Ewentualny `LM5069-1` tylko w osobnym torze i bez współdzielenia sterowania bramką z LM74800-Q1.
4. Cztery gałęzie QMAIN z niezależnymi rezystorami bramkowymi i izolowanymi termicznie padami drenów.
5. Sprzętowe zabezpieczenia niezależne od STM32 i firmware.

## Otwarte dane blokujące finalizację

Nadal brakuje między innymi: pełnego schematu QPRE, profilu automotive transients, konkretnego bocznika 0,3 mΩ, konkretnego rezystora precharge z krzywą energii impulsu, progów OVP/UVLO/OCP/OTP, czasu discharge, parametrów izolatora termicznego, stack-upu PCB oraz pomiarów prototypu.

Nie należy traktować obecnego projektu KiCad jako dokumentacji produkcyjnej ani deklarować zgodności automotive bez odpowiednich testów.

---

**Podpis:** Manus AI  
**Wpis wykonano:** 2026-12-31
