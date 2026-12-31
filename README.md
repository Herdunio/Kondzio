# Kondzio — Power Buffer do car audio

Projekt własnego, aktywnie zarządzanego bufora zasilania do samochodowych systemów car audio.

To nie jest projekt „większej rurki” ani samego banku kondensatorów. Celem jest zaprojektowanie kompletnego modułu włączanego w tor zasilania, który magazynuje energię, kontroluje proces ładowania i rozładowania, monitoruje parametry pracy oraz realizuje niezależne zabezpieczenia.

## Dokumentacja projektu

- [Założenia, stan ustaleń i plan rozwoju](docs/ZAŁOŻENIA_PROJEKTU.md)
- [Rejestr postępu prac](docs/POSTEP_PRAC.md)

## Zasada prowadzenia projektu

1. Wariant A jest jedyną aktywną konfiguracją bazową. Inne pojemności i warianty pozostają poza zakresem, dopóki nie zostaną jawnie ponownie otwarte.
2. Rozdzielamy decyzje zatwierdzone, rozwiązania kandydackie i kwestie otwarte. Kandydat komponentowy nie jest zatwierdzonym doborem.
3. Nie przypisujemy urządzeniu parametrów, których nie potwierdzono obliczeniami, dokumentacją producenta lub pomiarami.
4. Najpierw projekt techniczny i walidacja, komunikacja marketingowa dopiero na końcu.
5. Bezpieczeństwo sprzętowe nie może zależeć wyłącznie od firmware MCU.
