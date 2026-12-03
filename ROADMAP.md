# app-eeg-mne: roadmapa

**Wersja przeglądu:** 1.0.1 · **Data:** 2026-12-03

## Stan i zakres

Repozytorium utrzymuje dwie niezależne ścieżki dydaktyczne do odtworzenia, bez akwizycji sprzętowej i bez zastosowania diagnostycznego:

- [ERP CORE P3](notebook/eeg_P3_ERP_1.6.4.ipynb): oddball, amplituda P3 i dekodowanie cel/niecel; podział klasyfikatora według uczestników. Metoda 1.6.5 zachowuje starszą nazwę pliku. Osadzone wyniki 1.6.4 są historyczne i nie zastępują pełnego przebiegu metody 1.6.5.
- [Warsztat MNE/EEGBCI](mne-eeg-presentation/README.md): wyobrażanie ruchu, moc mu, CSP + LDA; walidacja według biegów tej samej osoby. Nie należy interpretować jej jako generalizacji między osobami.

[Audyt naukowy](docs/SCIENTIFIC_AUDIT.md) ustala ograniczenia metod. [Runbook](docs/runbook.md) pozostaje źródłem procedur uruchomienia.

## Priorytety i odbiór

| Priorytet | Wynik | Warunek odbioru |
| --- | --- | --- |
| P0 | Odtworzyć ERP CORE P3 metodą 1.6.5 w izolowanym środowisku na danych źródłowych. | Zapisać wersje danych i środowiska, SHA, metryki per fold, odrzucenia epok per warunek i status zbieżności ICA. Średnia AUC po foldach pozostaje metryką główną; OOF jest eksploracyjne. Nie przepisywać liczb 1.6.4. |
| P1 | Sprawdzić warsztat EEGBCI od pobrania danych do tabeli wyników i prezentacji. | Udokumentować podział biegów i dopasowanie CSP w granicach foldów. Co najmniej jeden pełny przebieg dydaktyczny musi być odtwarzalny. Nie łączyć metryk warsztatu z ERP CORE. |
| P1 | Ujednolicić opis pochodzenia tabel i rycin przed aktualizacją materiałów. | Każdy materiał wskazuje dane, konfigurację i wersję metody. Oddzielić testy statyczne, pełne odtworzenie i publikację; zachować materiały historyczne z wyraźnym oznaczeniem. |
| P2, warunkowo | Ocenić interoperacyjność MNE z jedną zatwierdzoną próbką EEG-BIDS z [app-eeg-neurolyze](https://github.com/MatPomGit/app-eeg-neurolyze). | Najpierw zbiór syntetyczny po osobnej walidacji BIDS. Porównać kanały, częstotliwość próbkowania, zdarzenia i jednostki. Nie włączać akwizycji ani prywatnych danych do tego repozytorium. |

## Granice wnioskowania

Podział uczestników dla klasyfikatora P3 nie dowodzi pełnej indukcyjnej generalizacji pipeline: ICA i kontrola jakości korzystają wcześniej z nieoznakowanego zapisu danej osoby. Przykład ERP CORE może służyć jako niezależny punkt odniesienia dla dydaktyki `roving_oddball` w [app-neuro-sim](https://github.com/MatPomGit/app-neuro-sim). Nie jest walidacją jego modelu ani zależnością wykonawczą. Nie zmieniać głównego protokołu, jeśli prosty odbiór odtwarzalności wystarczy do przygotowania materiału.
