# Dziennik pracy

Po każdej sesji pracy dopisz wpis (3–6 zdań): co zrobiłeś, co odkryłeś, jaki problem napotkałeś, co dalej.
Nagłówek wpisu to data w formacie RRRR-MM-DD.

## 2026-11-20
- Zrobiłem: …
- Odkryłem: …
- Problem / pytanie: …
- Następny krok: …

## 2026-12-15
- Zrobiłem: rachunek ręczny 8 wierszy z próbki w Excelu (Ctrl+F w historia.csv, wartości z pliku, poprawki, wkład = opłata / 4000), porównanie próbki przed i po czyszczeniu w notatniku, tabelę cech w sekcji 3.1.
- Odkryłem: kod czyszczący daje dla próbki dokładnie to samo co rachunek ręczny; suma wkładów w Excelu to 64,89 zł, tak jak w punktach kontrolnych; 182 wiersze historii mają identyczne cechy poza id, ale to przypadkowe zbieżności przy umowach nieokreślonych, nie powtórzenia.
- Problem / pytanie: czy usuwać „bliźniaków” – zdecydowałem, że nie, bo id się nie powtarza; czy awarie_6m i zgłoszenia_6m są liczone przed decyzją – przyjąłem to jako założenie.
- Następny krok: drzewo decyzyjne, zbiór testowy, model naiwny i próg decyzji z rachunku zysku.

## 2026-12-16
- Zrobiłem: podział historii 70/30 ze stratyfikacją, drzewo decyzyjne z doborem głębokości walidacją krzyżową (sekcja 3.2), próg decyzji z rachunku zysku, model naiwny umowa × pakiet i porównanie strategii na zbiorze testowym (sekcja 3.3).
- Odkryłem: najlepsze max_depth = 6 (AUC w CV 0,704), ale głębokości 5–8 dają prawie to samo; próg zależy od opłaty (0,709 przy 39,2 zł, 0,281 przy 99 zł); na teście drzewo daje +1128 zł, model naiwny +798 zł, a rabat dla wszystkich −53 565 zł.
- Problem / pytanie: moje wyniki różnią się od tych, które podało AI, bo koduję umowy nieokreślone jako 9999 – sprawdziłem, że kolejność strategii jest ta sama, a pierwszy podział drzewa jest czytelniejszy.
- Następny krok: zastosować drzewo do aktualnych abonentów, zapisać decyzja.csv z szacowanym zyskiem w zł, dopisać ograniczenia i ostatni raz sprawdzić repo przed obroną.

## 2026-12-17
- Zrobiłem: zastosowałem drzewo (dotrenowane na całej historii) do 2000 aktualnych abonentów, zapisałem wyniki/decyzja.csv (221 id), dodałem korektę szacunku zysku z testu, podsumowanie decyzji (sekcja 4) i ograniczenia z trzema sprawdzeniami na danych (sekcja 5).
- Odkryłem: model szacuje 7 013 zł zysku, ale na teście przeszacował zysk ok. 4-krotnie, więc realnie to ok. 1 700 zł; przedział zysku na teście jest szeroki (−1 359 … +3 610 zł), a liczba rabatów mocno zależy od założonej skuteczności (90–294).
- Problem / pytanie: zysk z akcji nie jest pewny – na obronie podam zakres i powiem, że najlepiej zacząć od pilotażu A/B.
- Następny krok: obrona – przejrzeć rachunek ręczny (8 wierszy), progi i rejestr AI.
