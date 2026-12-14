# Plan analizy (kamień 1: zapisz i wyślij PRZED analizą)

## Pytanie biznesowe własnymi słowami
Dział utrzymania operatora internetu decyduje, którym z 2000 obecnych abonentów wysłać rabat 80 zł, żeby zatrzymać tych, którzy chcą odejść. Decyzję podejmie na podstawie przewidywanego prawdopodobieństwa odejścia każdego abonenta (model wyuczony na historii 4000 abonentów) i jego opłaty miesięcznej. Odpowiedzią jest lista id_abonenta w `wyniki/decyzja.csv` oraz szacowany łączny oczekiwany zysk z rabatów w zł.

## Hipotezy
- Abonenci z umową na czas nieokreślony odchodzą częściej niż z umową na czas określony, bo mogą zrezygnować bez kary.
- Abonenci z większą liczbą awarii w ostatnich 6 miesiącach odchodzą częściej, bo awarie obniżają zadowolenie z usługi.
- Abonenci z krótkim stażem odchodzą częściej niż długoletni, bo nie są jeszcze przywiązani do operatora.
- Abonenci z umową określoną, którym zostało mało dni do końca umowy, odchodzą częściej niż ci daleko od końca, bo zbliża się moment, w którym mogą odejść bez kary.
- Rabat opłaca się głównie w droższych pakietach (L), bo przy tym samym p(odejścia) wartość zatrzymanego abonenta jest wyższa.

## Co może być nie tak z danymi
- powtórzone wiersze / powtórzone id_abonenta w historii,
- różne zapisy etykiety `odszedl` (np. tak/nie zamiast 1/0),
- jednostki opłaty: część kwot może być w groszach zamiast w złotych (sprawdzę opłaty w podziale na pakiet),
- puste `dni_do_konca_umowy` – czy to brak danych, czy umowa na czas nieokreślony (sprawdzę zgodność z kolumną `umowa`),
- zakresy wartości: ujemne dni, staż 0 lub ponad 120 mies., nierealne liczby awarii,
- kolumny podejrzanie dobre (przeciek): dodatkowe kolumny z CRM mogą być uzupełniane po fakcie (np. po wypowiedzeniu) – porównam rozkład w historii i w pliku `aktualni.csv` oraz siłę związku z `odszedl`,
- zgodność kolumn i kategorii między `historia.csv` a `aktualni.csv`.

## Plan analizy
1. Wczytanie danych, kontrola jakości, czyszczenie; każda decyzja w kodzie z uzasadnieniem; punkty kontrolne.
2. Rachunek ręczny dla 8 wierszy z `probka_reczna.csv` i porównanie z kodem.
3. Lista cech: które są znane w dniu decyzji (wolno ich użyć), a które nie (przeciek).
4. Podział historii na zbiór uczący i testowy (np. 70/30, stratyfikacja po `odszedl`).
5. Drzewo decyzyjne (scikit-learn), dobór głębokości walidacją krzyżową; wykres drzewa / reguły.
6. Ocena na zbiorze testowym: AUC, macierz pomyłek, ale przede wszystkim zysk z decyzji na zbiorze testowym.
7. Punkty odniesienia: model naiwny (np. odsetek odejść w grupie umowa × pakiet), „rabat dla nikogo” (0 zł) i „rabat dla wszystkich”.

## Jak przełożę wynik na decyzję
Dla każdego abonenta: zysk = p(odejścia) × 0,40 × (12 × opłata × 0,60) − 80 zł. Rabat dostaje abonent, dla którego zysk > 0, czyli gdy p(odejścia) > 80 / (0,40 × 12 × opłata × 0,60) = 80 / (2,88 × opłata). Próg zależy więc od opłaty (np. przy 49 zł ok. 0,57, przy 99 zł ok. 0,28), a nie wynosi 0,5. Łączny szacowany efekt = suma zysków wybranych abonentów.
