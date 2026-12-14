# Rejestr użycia AI

Każde użycie narzędzia AI (czat, asystent w edytorze) zapisz jako osobny wpis. Wpis bez kolumny „Jak sprawdziłem”
się nie liczy. Wymagane: co najmniej 8 kompletnych wpisów, w tym co najmniej 2 z decyzją „zmienione” albo „odrzucone”.
Prompty kopiuj dosłownie. Na obronie możesz zostać poproszony o pokazanie rozmowy.

## Wpis 1 — 2026-12-14
**Cel:** przygotowanie PLAN.md oraz sekcji 1–2 notatnika (wczytanie danych, kontrola jakości, punkty kontrolne).
**Prompt:** „dobra więc chciałbym żebyś mi to zrobił tylko zasada jest taka że bedziemy robić po 1/4 zadania czyli rzokładamy na 4 dni” (z dołączonymi plikami zadania: OPIS_DANYCH.md, historia.csv, aktualni.csv, szablony).
**Odpowiedź AI (skrót):** Claude napisał PLAN.md i komórki sekcji 1–2: ujednolicenie etykiety tak/nie/1/0, podział opłat > 1000 przez 100 (grosze), puste dni_do_konca_umowy uznane za umowę nieokreśloną (9999 + flaga), wyłączenie kolumny kontakt_dzial_utrzyman jako przecieku, punkty kontrolne 4000 / 18,4 / 64,89.
**Jak sprawdziłem:** (UZUPEŁNIJ po sprawdzeniu) np. Restart & Run All bez błędów; w Excelu filtr na pakiet L – opłaty 7920 i 9900 są tylko tam, a w aktualni.csv maks. opłata to 99; policzyłem w Excelu odsetek odejść (tak + 1) / 4000.
**Decyzja:** przyjęte.
