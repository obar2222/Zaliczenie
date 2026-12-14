# Dziennik pracy

Po każdej sesji pracy dopisz wpis (3–6 zdań): co zrobiłeś, co odkryłeś, jaki problem napotkałeś, co dalej.
Nagłówek wpisu to data w formacie RRRR-MM-DD.

## 2026-12-14
- Zrobiłem: napisałem PLAN.md (pytanie, 5 hipotez, próg decyzji z rachunku zysku), wczytałem oba pliki i przeszedłem kontrolę jakości w sekcji 2 notatnika; zapisałem punkty kontrolne (4000 abonentów, 18,4% odejść, średnia opłata 64,89 zł).
- Odkryłem: etykieta `odszedl` jest zapisana raz jako tak/nie, raz jako 1/0; 404 opłaty w pakiecie L są w groszach (7920, 9900); puste `dni_do_konca_umowy` to dokładnie umowy nieokreślone; `kontakt_dzial_utrzyman` daje 88% odejść przy 1 i ma same zera w pliku aktualnych, więc to przeciek.
- Problem / pytanie: jak wpisać brak końca umowy do drzewa – na razie 9999 dni plus flaga `umowa_nieokreslona`.
- Następny krok: rachunek ręczny 8 wierszy z próbki w Excelu i porównanie z kodem, lista cech dozwolonych w dniu decyzji.
