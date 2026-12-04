# Instrukcje projektowe

Stosuj KISS, zachowuj dane badawcze poza repozytorium i nie publikuj bez zatwierdzenia. Przed zmianą sprawdź dokładny SHA i wykonaj właściwe testy.

## Runbook (obowiązkowy)
Utrzymuj [runbook](docs/runbook.md) jako kanoniczną instrukcję operacyjną. Aktualizuj go w tym samym PR co zmiana poleceń, środowiska lub procedur awaryjnych; nie usuwaj ani nie duplikuj.

## GUI (KISS)
Jeśli GUI jest potrzebne, twórz prosty, surowy interfejs: standardowe kontrolki, neutralne kolory, zwarty układ i czytelne statusy/logi. Okno desktopowe domyślnie ok. 760×530 px (wzorzec AutoCzat), skalowalne; bez wymuszonej maksymalizacji, ozdobników i nadmiaru paneli. Dopasuj rozmiar do zadania, DPI i dostępności; nie blokuj uzasadnionych wyjątków.

## Polityka przechowywania danych (v1.0.1)

Zero-spend. Preferuj aktualizację istniejących plików; maks. 5 nowych śledzonych plików na PR bez osobnej zgody. Nie commituj buildów, cache, logów, zrzutów, duplikatów ani tymczasowych wyników. Zachowuj wymagane źródła i dowody naukowe; dane duże lub chronione trzymaj w zatwierdzonym magazynie lokalnym, nie usuwaj automatycznie. CI domyślnie nie przesyła artefaktów diagnostycznych ani cache; zakaz zrzutów/filmów/trace Playwright i `site-visual-checks`. Dopuszczone artefakty: jawna zgoda, potwierdzone saldo Actions Storage poniżej 75%, retencja 1 dzień, maks. 10 MiB łącznie na run przed uploadem. Przy nieznanym saldzie lub >=75% nie przesyłaj. Wymagane pakiety instalacyjne i GitHub Pages tylko jako osobno zatwierdzony wyjątek z jawnym limitem i retencją 1 dzień; nie duplikuj Release i Actions artifact. Eksport i Pages wymagają osobnego ręcznego uruchomienia z `storage-approved=true` po kontroli salda; jest to deklaracja dla jednego uruchomienia, nie pomiar. Ponowienie wymaga ponownego potwierdzenia. CI nie zapisuje generowanych materiałów na gałęziach; wymagane wyniki naukowe aktualizuj świadomie po lokalnej walidacji. Nie uruchamiaj płatnych kontroli. Raportuj liczbę nowych plików i wyjątki w PR.
