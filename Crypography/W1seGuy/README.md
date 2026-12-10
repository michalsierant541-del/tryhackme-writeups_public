# TryHackMe — W1seGuy

* **Platforma:** TryHackMe
* **Kategoria:** Cryptography
* **Poziom:** Easy
* **Temat:** analiza kodu źródłowego serwera w Pythonie i szyfr XOR z powtarzającym się kluczem

## Czego się nauczyłem

* Jak działa szyfr XOR z powtarzającym się kluczem i dlaczego krótki klucz jest słaby.
* Jak atak ze znanym tekstem jawnym (*Known-Plaintext Attack*, tzw. *crib-dragging*) pozwala odzyskać klucz, gdy znany jest format danych.
* Jak czytać kod źródłowy serwera pod kątem błędów projektowych w kryptografii.

## Błędy projektowe

* Klucz o stałej, krótkiej długości (5 znaków), powtarzany cyklicznie dla całej wiadomości.
* Przewidywalny format danych, który daje atakującemu znany tekst jawny.

## Jak to naprawić (Mitigation)

* Nie budować własnych mechanizmów szyfrujących — używać sprawdzonego szyfrowania uwierzytelnionego, np. **AES-GCM**.
* Klucz jednorazowy (*One-Time Pad*) musiałby mieć długość co najmniej równą wiadomości i nigdy nie być używany ponownie.
* Klucze generować kryptograficznie bezpiecznym generatorem, np. `secrets`, a nie modułem `random`.
