# Symulator Ruchu Cząstki w Cyklotronie

Projekt symulacyjny stworzony w języku Python w ramach przedmiotu **Fizyka Ogólna** na Politechnice Warszawskiej (Wydział Elektroniki i Technik Informacyjnych).

Aplikacja modeluje ruch cząstek naładowanych w cyklotronie, wizualizując działanie siły Lorentza, przyspieszanie w szczelinie między duantami oraz proces ekstrakcji wiązki.

## Główne funkcjonalności

-**Modelowanie fizyczne:** Symulacja uwzględnia ruch w jednorodnym polu magnetycznym oraz przyspieszanie zmiennym polem elektrycznym w rezonansie cyklotronowym.

-**Różne typy cząstek:** Możliwość symulacji dla **Protonu**, **Deuteronu** oraz **Cząstki Alfa** (z uwzględnieniem różnic w masie i ładunku)].

-**Interaktywny panel sterowania:** Zmiana parametrów w czasie rzeczywistym:

-**B Cyklotron [T]:** Regulacja indukcji pola magnetycznego zakrzywiającego tor cząstki.

-**Napięcie [kV]:** Amplituda napięcia przyspieszającego w szczelinie.

-**B Tunel [T]:** Sterowanie dodatkowym polem magnetycznym w tunelu wylotowym (możliwość zakrzywiania wiązki na wyjściu).

-**Precyzja obliczeń:** Zastosowanie numerycznej metody **symplektycznej Eulera**, która zapewnia lepszą stabilność energetyczną układu niż standardowe metody całkowania.
