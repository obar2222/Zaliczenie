# Rejestr użycia AI

Każde użycie narzędzia AI (czat, asystent w edytorze) zapisz jako osobny wpis. Wpis bez kolumny „Jak sprawdziłem”
się nie liczy. Wymagane: co najmniej 8 kompletnych wpisów, w tym co najmniej 2 z decyzją „zmienione” albo „odrzucone”.
Prompty kopiuj dosłownie. Na obronie możesz zostać poproszony o pokazanie rozmowy.

## Wpis 1 — 2026-12-14
**Cel:** przygotowanie PLAN.md oraz sekcji 1–2 notatnika (wczytanie danych, kontrola jakości, punkty kontrolne).
**Prompt:** „dobra więc chciałbym żebyś mi to zrobił tylko zasada jest taka że bedziemy robić po 1/4 zadania czyli rzokładamy na 4 dni” (z dołączonymi plikami zadania: OPIS_DANYCH.md, historia.csv, aktualni.csv, szablony).
**Odpowiedź AI (skrót):** Claude napisał PLAN.md i komórki sekcji 1–2: ujednolicenie etykiety tak/nie/1/0, podział opłat > 1000 przez 100 (grosze), puste dni_do_konca_umowy uznane za umowę nieokreśloną (9999 + flaga), wyłączenie kolumny kontakt_dzial_utrzyman jako przecieku, punkty kontrolne 4000 / 18,4 / 64,89.
**Jak sprawdziłem:** uruchomiłem notatnik od początku (Restart & Run All) bez błędów; sprawdz_repo.py pokazał OK dla hipotez, wykonania notatnika i punktów kontrolnych; wartości etykiety odszedl sprawdziłem osobno (wpis 3), opłaty w groszach sprawdzam w Excelu (wpis 2).
**Decyzja:** przyjęte.

## Wpis 2 — 2026-12-14
**Cel:** zrozumieć i uzasadnić decyzję, że opłaty 7920 i 9900 w pakiecie L to grosze, oraz dowiedzieć się, jak to sprawdzić samodzielnie w Excelu.
**Prompt:** „W danych abonentów internetu pakiet L ma opłaty 79,2 i 99,0 zł, ale część wierszy ma 7920 i 9900. Skąd wiadomo, że to grosze, a nie błąd wpisu albo inna stawka? Jak mogę to sprawdzić sam w Excelu?”
**Odpowiedź AI (skrót):** AI podało 5 poszlak za groszami: wartości to dokładnie 100 × istniejące ceny L (92 wiersze 7920, 312 wierszy 9900); proporcja tańszej ceny jest taka sama w obu grupach (ok. 22,5%); staż, awarie, zgłoszenia i odsetek odejść są podobne; problem występuje tylko w pakiecie L i tylko w historii; ceny tworzą siatkę „pełna i −20%”, do której pasują dopiero po podzieleniu przez 100. Zaproponowało tabelę przestawną pakiet × opłata i kolumnę pomocniczą =C2>1000 w Excelu.
**Jak sprawdziłem:** otworzyłem historia.csv w Excelu i zrobiłem tabelę przestawną pakiet × oplata_mies_zl (licznik id_abonenta): 7920 (92 wiersze) i 9900 (312 wierszy) występują tylko w pakiecie L, razem 404; w L poza nimi są tylko 79,2 (94) i 99 (324), a S i M mają wyłącznie normalne ceny – zgodnie z odpowiedzią AI.
**Decyzja:** zmienione – dzielenie opłat > 1000 przez 100 zostaje, ale dodałem w notatniku (sekcja 2.4) porównanie stażu, awarii, zgłoszeń i odsetka odejść dla obu grup pakietu L jako dodatkowe uzasadnienie, że to ta sama grupa klientów zapisana w groszach.
## Wpis 3 — 2026-12-14
**Cel:** zrozumieć, dlaczego kolumna odszedl wczytuje się jako tekst, i sprawdzić, jakie wartości w niej są, zanim policzę odsetek odejść.
**Prompt:** „Plik CSV ma separator średnik, przecinek dziesiętny i kodowanie UTF-8. Po wczytaniu w pandas kolumna odszedl ma typ object zamiast int. Co to oznacza i jak sprawdzić, jakie wartości w niej są?”
**Odpowiedź AI (skrót):** Typ tekstowy oznacza, że w kolumnie są wartości nieliczbowe; separator i kodowanie nie mają z tym związku. AI zaproponowało value_counts(dropna=False) i podało 4 wartości (nie 1675, 0 1589, tak 374, 1 362) bez braków; przed liczeniem trzeba zamienić tak→1, nie→0. Dodało, że w nowszym pandas typ może się nazywać str zamiast object.
**Jak sprawdziłem:** uruchomiłem w notatniku historia_raw["odszedl"].value_counts(dropna=False): wyszło nie 1675, 0 1589, tak 374, 1 362 (razem 4000, bez NaN), tak jak podało AI. W wyniku dtypes kolumna odszedl ma u mnie typ str (pandas 3), nie object.
**Decyzja:** zmienione – wyjaśnienie przyjąłem, ale poprawiłem w notatniku opis w sekcji 1: zamiast „typ object” jest „typ tekstowy (str w pandas 3, object w starszych wersjach)”, bo tak pokazuje moja wersja pandas.

## Wpis 4 — 2026-12-15
**Cel:** ustalić, jak policzyć „wkład w wynik” jednego wiersza w rachunku ręcznym, i dostać formuły Excela.
**Prompt:** „Robię w Excelu rachunek ręczny dla 8 abonentów z probka_reczna.csv: opłata, awarie, odszedl z pliku i po czyszczeniu (opłaty > 1000 dzielę przez 100, tak/nie zamieniam na 1/0). Wzór ma kolumnę „wkład w wynik”. Jak sensownie zdefiniować wkład jednego wiersza w średnią opłatę i w odsetek odejść? Podaj formuły Excela.”
**Odpowiedź AI (skrót):** Wkład wiersza = wartość po czyszczeniu / N (dla średniej opłaty w zł, dla odsetka odejść ×100 w p.p.), dzięki czemu wkłady sumują się do wyniku; podało formuły Excela i wartości dla 8 wierszy (np. K12710: 7920 → 79,2, wkład 0,0198 zł). Zauważyło też, że 182 wiersze historii są identyczne we wszystkich kolumnach poza id, i zasugerowało, że mogą to być powtórzenia, przez co N byłoby mniejsze niż 4000.
**Jak sprawdziłem:** w Excelu na całej historii dodałem kolumnę opłata po czyszczeniu =JEŻELI(C2>1000;C2/100;C2) i wkład =K2/4000; suma wkładów wyszła 64,89 zł, czyli tyle co średnia opłata w punktach kontrolnych. Sugestię o powtórzeniach przeanalizowałem z pomocą AI w czacie roboczym: 99% „bliźniaków” to umowy nieokreślone (bez dni do końca umowy mają mniej cech, którymi mogłyby się różnić), a podobne zbieżności (73) są w aktualni.csv, gdzie to inni, obecni klienci.
**Decyzja:** zmienione – definicję wkładu przyjąłem, sugestię usunięcia 182 wierszy jako powtórzeń odrzuciłem: id_abonenta się nie powtarza, a zbieżności cech wynikają z małej liczby cech przy umowach nieokreślonych, więc N zostaje 4000.

## Wpis 5 — 2026-12-15
**Cel:** pokazać w notatniku 8 wierszy z probka_reczna.csv przed i po czyszczeniu, żeby porównać kod z rachunkiem ręcznym w Excelu.
**Prompt:** „Napisz komórkę pandas, która wczytuje probka_reczna.csv (8 id) i pokazuje te wiersze z historii przed czyszczeniem i po czyszczeniu obok siebie. Mam DataFrame'y historia_raw i historia.”
**Odpowiedź AI (skrót):** Komórka łączy próbkę z historia_raw i historia (merge po id_abonenta z sufiksami _przed/_po), ustawia kolumny parami, dodaje informację, czy wiersz został po czyszczeniu, i wyświetla tabelę w transpozycji (8 abonentów w kolumnach). AI podało, że _po musi się zgadzać z kolumnami „po czyszczeniu” w rachunek_reczny.xlsx.
**Jak sprawdziłem:** uruchomiłem komórkę w notatniku i porównałem tabelę z moim rachunek_reczny.xlsx wiersz po wierszu: dla wszystkich 8 id opłata, awarie i odszedl po czyszczeniu są takie same (K12710 i K12828: 7920 → 79,2; „nie” → 0), a każdy wiersz ma w_historii_po = tak, czyli nic nie zostało usunięte.
**Decyzja:** przyjęte – komórkę wkleiłem bez zmian do sekcji „Rachunek ręczny” i dopisałem pod nią wniosek z porównania.

## Wpis 6 — 2026-12-15
**Cel:** ustalić, których kolumn wolno użyć w modelu, czyli które są znane w dniu decyzji (wymagany element raportu).
**Prompt:** „Przewiduję, czy abonent odejdzie w ciągu 6 miesięcy; decyzję o rabacie podejmuję dziś dla obecnych abonentów. Które kolumny wolno użyć w modelu: pakiet, oplata_mies_zl, umowa, dni_do_konca_umowy, staz_mies, awarie_6m, zgloszenia_6m, kontakt_dzial_utrzyman? Uzasadnij każdą.”
**Odpowiedź AI (skrót):** 7 z 8 kolumn wolno użyć; kontakt_dzial_utrzyman to przeciek (87,8% odejść przy 1, 3,3% przy 0, w aktualnych same zera). Puste dni_do_konca_umowy to umowy nieokreślone – AI zaproponowało wpisać −1. awarie_6m i zgloszenia_6m tylko przy założeniu, że dotyczą 6 mies. przed decyzją (podobne średnie w historii i aktualnych).
**Jak sprawdziłem:** w notatniku w sekcji 2.6 odczytałem: przy kontakcie = 1 odeszło 87,8%, przy 0 – 3,3%; w aktualni.csv rozkład kontaktu to {0: 2000}, czyli zgadza się z odpowiedzią AI i z moją wcześniejszą decyzją o przecieku.
**Decyzja:** zmienione – listę cech przyjąłem, ale zamiast proponowanego −1 zostawiłem 9999 dla umów nieokreślonych (dla drzewa działa tak samo, a czyta się jak „brak końca umowy”, nie „umowa skończona”); założenie o oknie 6 mies. dla awarii i zgłoszeń dopisałem w tabeli cech w sekcji 3.1.

## Wpis 7 — 2026-12-16
**Cel:** podzielić historię na zbiór uczący i testowy oraz wytrenować drzewo decyzyjne z doborem głębokości.
**Prompt:** „Mam w notatniku DataFrame historia (po czyszczeniu, kolumna odszedl 0/1) i listę CECHY z 7 cechami liczbowymi. Jak w scikit-learn podzielić dane 70/30 ze stratyfikacją po odszedl i wytrenować DecisionTreeClassifier z doborem max_depth walidacją krzyżową? Chcę też narysować drzewo albo wypisać je jako reguły.”
**Odpowiedź AI (skrót):** train_test_split 70/30 ze stratify=y, GridSearchCV po max_depth 1–10 z 5-krotną walidacją tylko na zbiorze uczącym, scoring roc_auc (accuracy nie nadaje się przy 18% odejść), min_samples_leaf=20; rysunek plot_tree (3 poziomy) i reguły export_text. U siebie (z kodowaniem −1) AI dostało max_depth = 7, AUC 0,695.
**Jak sprawdziłem:** uruchomiłem kod w notatniku (sekcja 3.2): podział 2800 / 1200, odsetek odejść 0,184 w obu zbiorach; najlepsze max_depth = 6, AUC w CV 0,704 – inaczej niż u AI, bo puste dni koduję jako 9999, nie −1; AUC dla głębokości 5–8 jest prawie takie samo (0,684–0,704). Pierwszy podział drzewa oddziela umowy nieokreślone od określonych.
**Decyzja:** przyjęte – kod wkleiłem bez zmian; różnicę w wyniku wyjaśnia moje kodowanie umów nieokreślonych.

## Wpis 8 — 2026-12-16
**Cel:** wyprowadzić próg decyzji z rachunku zysku i porównać drzewo z modelem naiwnym na zbiorze testowym.
**Prompt:** „Mam z drzewa prawdopodobieństwo odejścia dla zbioru testowego (drzewo.predict_proba). Rabat kosztuje 80 zł, zatrzymuje 40% odchodzących, a zatrzymany abonent jest wart 12 × opłata × 0,6. Jaki próg prawdopodobieństwa przyjąć, żeby dać rabat? Do porównania chcę też prosty model naiwny: odsetek odejść w grupach umowa × pakiet policzony na zbiorze uczącym. Jak to zapisać w pandas?”
**Odpowiedź AI (skrót):** Próg p > 80 / (0,40 × wartość), czyli zależny od opłaty (np. 0,403 przy 69 zł, 0,281 przy 99 zł), a nie 0,5. Model naiwny = odsetek odejść w grupach umowa × pakiet na zbiorze uczącym. Strategie (nikomu, wszystkim, naiwny, drzewo) oceniane na teście zyskiem z faktycznych odejść: 0,4 × wartość − 80 dla odchodzącego, −80 dla zostającego. U siebie AI dostało: naiwny 72 rabaty / ok. +800 zł, drzewo 110 / ok. +2200 zł.
**Jak sprawdziłem:** policzyłem próg dla 69 zł w kalkulatorze: 80 / (0,40 × 12 × 69 × 0,6) = 80 / 198,72 = 0,4026 – w tabeli progów w notatniku jest 0,403. Odczytałem porównanie na teście: nikomu 0 zł, wszystkim −53 565 zł, naiwny 72 rabaty / +798 zł, drzewo 115 rabatów / +1128 zł. Model naiwny wyszedł identycznie jak u AI; zysk drzewa jest niższy niż u AI, bo moje drzewo ma inną głębokość i kodowanie, ale drzewo nadal wygrywa z naiwnym.
**Decyzja:** przyjęte – kod wkleiłem bez zmian do sekcji 3.3.

## Wpis 9 — 2026-12-17
**Cel:** zastosować drzewo do aktualnych abonentów, zapisać wyniki/decyzja.csv i oszacować zysk z rabatów w zł.
**Prompt:** „Mam wytrenowane drzewo (zmienna drzewo), listę CECHY i DataFrame aktualni (po czyszczeniu, 2000 obecnych abonentów, bez odszedl). Jak policzyć dla każdego p(odejścia), wybrać tych, u których p > 80 / (0,40 × 12 × opłata × 0,60), zapisać ich id_abonenta do wyniki/decyzja.csv (jedna kolumna id_abonenta, nagłówek jak we wzorze dane/decyzja_wzor.csv) i oszacować łączny oczekiwany zysk w zł? Czy drzewo przed użyciem na aktualnych trzeba dotrenować na całej historii?”
**Odpowiedź AI (skrót):** Dotrenować to samo drzewo (te same ustawienia) na całej historii, a jakość raportować z testu 70/30. Kod: kontrola cech aktualnych (asserty), p(odejścia), próg, oczekiwany zysk = p × 0,4 × wartość − 80, rabat gdy p > próg, zapis id z nagłówkiem wziętym ze wzoru. AI zastrzegło, że zysk przewidywany przez model jest zawyżony (na teście przewidywało ok. 4400 zł, faktycznie wyszło ok. 2200 zł).
**Jak sprawdziłem:** uruchomiłem kod w notatniku (sekcja 4): drzewo na całej historii ma głębokość 6 i 43 liście; rabat dla 221 z 2000 abonentów, głównie umowy nieokreślone w pakietach L i M; oczekiwany zysk z modelu 7 013 zł przy koszcie rabatów 17 680 zł; nagłówek wzoru to id_abonenta, plik decyzja.csv ma nagłówek i 221 id. Na moim zbiorze testowym model przewidywał 4 571 zł, a faktycznie wyszło 1 128 zł (współczynnik 0,25).
**Decyzja:** zmienione – kod AI przyjąłem, ale dodałem komórkę z korektą szacunku: oczekiwany zysk z modelu mnożę przez współczynnik z testu (0,25), więc jako realny efekt decyzji podaję ok. 1 731 zł, a nie 7 013 zł.

## Wpis 10 — 2026-12-17
**Cel:** zebrać ograniczenia analizy do sekcji 5: czego dane nie mówią, co mogłoby zmienić decyzję, co sprawdziłbym dalej.
**Prompt:** „Kończę projekt: drzewo (max_depth 6, AUC w CV 0,704) daje rabat 221 z 2000 obecnych abonentów; model szacuje zysk 7 013 zł, ale na teście przewidywał 4 571 zł, a faktycznie wyszło 1 128 zł, więc po korekcie podaję ok. 1 731 zł. Założyłem, że awarie_6m i zgloszenia_6m dotyczą 6 mies. przed decyzją, wyłączyłem kontakt_dzial_utrzyman jako przeciek. Jakie są najważniejsze ograniczenia tej analizy: czego dane nie mówią, co mogłoby zmienić decyzję, co sprawdziłbym, mając więcej czasu lub danych?”
**Odpowiedź AI (skrót):** Najważniejsze: brak danych o reakcji na rabat (40% to założenie, model przewiduje ryzyko, nie efekt rabatu), niepewne okno pomiaru awarii, brak dat, wątpliwość co do 182 „bliźniaków”. Co może zmienić decyzję: szeroki przedział zysku na teście (u AI bootstrap −250 … +4 800 zł), przeszacowane p w wybranych liściach (u AI 0,50 wobec 0,43), wrażliwość na skuteczność rabatu (u AI 101 / 257 / 365 rabatów przy 30 / 40 / 50%), budżet. Dalej: pilotaż A/B, bootstrap, kalibracja, inne modele, analiza wrażliwości, rozmowa z właścicielem CRM, walidacja czasowa.
**Jak sprawdziłem:** trzy tezy policzyłem na swoich danych w komórce w sekcji 5: 95% przedział bootstrap zysku na teście to −1 359 … +3 610 zł; u wybranych w teście średnie p = 0,50, a faktyczny odsetek odejść 0,37; przy skuteczności 30% / 40% / 50% rabat dostaje 90 / 221 / 294 abonentów. Kierunek wniosków AI się potwierdził, liczby są inne, bo mam inne drzewo.
**Decyzja:** zmienione – z odpowiedzi wybrałem tylko punkty dotyczące moich danych, liczby AI zastąpiłem własnymi z komórki w sekcji 5, a pominąłem ogólne propozycje (np. pełną analizę wrażliwości marży), których nie liczyłem.
