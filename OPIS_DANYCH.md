# T05. Komu dać rabat, żeby abonent nie odszedł?

Zestaw danych dla indeksu **5**. Dane są wyłącznie Twoje: inni studenci mają inne liczby i inne problemy w danych.

## Sytuacja
Operator internetu ma historię 4000 abonentów z informacją, kto odszedł w ciągu pół roku. Dział utrzymania chce dać rabat 80 zł obecnym abonentom zagrożonym odejściem. Rabat zatrzymuje 40% osób, które bez niego by odeszły. Abonent, który zostaje, przynosi przez rok 12 × opłata miesięczna × 60% marży. Dane z CRM łączą informacje z umów i z obsługi klienta.

## Pytanie
Którym obecnym abonentom dać rabat, żeby oczekiwany zysk był jak największy?

## Parametry z opisu biznesowego
- rabat: 80 zł; skuteczność 40%; wartość zatrzymanego: 12 × opłata × 0,60
- zysk z rabatu dla abonenta = p(odejścia) × 0,40 × wartość − 80 zł

## Pliki
### dane/historia.csv
| kolumna | znaczenie |
|---|---|
| id_abonenta | identyfikator |
| pakiet | S / M / L |
| oplata_mies_zl | opłata miesięczna |
| umowa | okreslony / nieokreslony |
| dni_do_konca_umowy | dni do końca umowy (puste przy umowie na czas nieokreślony) |
| staz_mies | staż [mies.] |
| awarie_6m | awarie w 6 mies. |
| zgloszenia_6m | zgłoszenia do obsługi w 6 mies. |
| odszedl | czy odszedł w ciągu 6 mies. |
| … | w niektórych zestawach dodatkowe kolumny z CRM |

### dane/aktualni.csv
| kolumna | znaczenie |
|---|---|
| … | te same cechy dla 2000 obecnych abonentów, bez odszedl |

Pliki CSV: separator `;`, przecinek dziesiętny, kodowanie UTF-8. Opis kolumn podaje znaczenie zamierzone; dane mogą od niego odbiegać — to część zadania.

## Wynik decyzji
`wyniki/decyzja.csv`: id_abonenta — abonenci, którym dajemy rabat (dowolna liczba). Wzór nagłówka: `dane/decyzja_wzor.csv`.

## Wzory plików wyników
| wzór w paczce | plik do oddania |
|---|---|
| `dane/punkty_kontrolne_wzor.json` | `wyniki/punkty_kontrolne.json` (wpisz liczby w miejsce null) |
| `dane/rachunek_reczny_wzor.xlsx` | `wyniki/rachunek_reczny.xlsx` |
| `dane/decyzja_wzor.csv` | `wyniki/decyzja.csv` |

## Punkty kontrolne (`wyniki/punkty_kontrolne.json`)
- `liczba_abonentow_historia_po_czyszczeniu`: historia bez powtórzeń
- `odsetek_odejsc_proc`: odsetek odejść w historii [%]
- `srednia_oplata_zl`: średnia opłata miesięczna [zł]

## Wymagane elementy raportu (poza wspólnymi z regulaminu)
- lista cech z uzasadnieniem, czy wolno ich użyć (czy są znane w dniu decyzji)
- drzewo (wykres lub reguły) i ocena na zbiorze testowym
- próg decyzji wyprowadzony z rachunku zysku, a nie 0,5

## Próbka ręczna
`dane/probka_reczna.csv` zawiera 8 identyfikatorów. Dla każdego pokaż w `wyniki/rachunek_reczny.xlsx` (bez Pythona; wzór: `dane/rachunek_reczny_wzor.xlsx`): wartości z pliku, co z nimi zrobiłeś i dlaczego, wartość po czyszczeniu i wkład tego wiersza w wynik. Obrona zaczyna się od tych wierszy.
