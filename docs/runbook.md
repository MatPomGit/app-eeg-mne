# Runbook app-eeg-mne

## Przygotowanie
Sprawdź `git rev-parse HEAD`, `git status --short`, [AGENTS.md](../AGENTS.md), uprawnienia i dostępne zasoby. Używaj izolowanego środowiska; wersje zależności zgodnie z [CI](../.github/workflows/scientific-content.yml). Nie uruchamiaj niezaufanych PR na stałym runnerze.

## Weryfikacja i uruchomienie
```bash
python -m unittest discover -s tests -v
python -m unittest discover -s notebook/tests -v
python -m http.server 8000 --bind 127.0.0.1 --directory site
```

Witryna statyczna działa lokalnie; ostatnie polecenie zatrzymaj przez Ctrl+C. Odtwarzanie EEG wykonuj według instrukcji w README i notebookach, ze zweryfikowanymi danymi i zależnościami. Zapisuj parametry preprocessing, zdarzenia, liczbę prób i wykluczenia. Nie kopiuj danych osób badanych do witryny. Nie utożsamiaj demonstracji metod z wynikami empirycznymi.

## Diagnostyka i zatrzymanie
Przy FAIL zapisz pierwszy błąd, dokładny SHA, polecenie i wersje narzędzi. Napraw przyczynę i powtórz właściwy test. Zatrzymuj tylko własne procesy, zachowaj wyniki częściowe. Brak danych lub środowiska oznacz NOT_RUN/UNAVAILABLE.

## Odtworzenie i odbiór
Zabezpiecz konfiguracje i wyniki w uprawnionym magazynie; odtwórz poprzedni zweryfikowany SHA w osobnym katalogu i ponownie uruchom kontrole. Nie wykonuj force-push ani automatycznego usuwania danych. W PR zapisz wyniki PASS/FAIL/NOT_RUN oraz blokady. Publikacja i zmiany produkcyjne wymagają odrębnej zgody.

## Actions Storage

Stosuj politykę AGENTS.md. Odtwarzanie EEG bez uploadu jest domyślne; ręczny eksport wymaga `export-materials=true` i `storage-approved=true` po sprawdzeniu salda. Limit 10 MiB obejmuje sumę czterech źródłowych plików, retencja 1 dzień. Pages wymaga odrębnego ręcznego uruchomienia z `storage-approved=true`, limit 50 MiB. Nie ponawiaj zatwierdzonego run bez nowej zgody. Cache pip wyłączony. CI nie wykonuje automatycznych commitów; wymagane materiały naukowe aktualizuj świadomie po lokalnej walidacji. Nie przechowuj danych EEG uczestników w Git ani artefaktach.
