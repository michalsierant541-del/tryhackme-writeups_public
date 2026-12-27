# TryHackMe — Confidential

* **Platforma:** TryHackMe
* **Kategoria:** Digital Forensics / Document Analysis
* **Poziom:** Easy
* **Temat:** analiza struktury pliku PDF, wyodrębnianie osadzonych obrazów i błędy w redakcji dokumentów

## Czego się nauczyłem

* Jak plik PDF przechowuje osadzone grafiki jako osobne obiekty (warstwy), zamiast łączyć je w jeden płaski obraz.
* Jak używać narzędzia `pdfimages` z pakietu `poppler-utils` do inspekcji zasobów dokumentu oraz wyodrębniania surowych grafik.
* Jak na podstawie metadanych (wymiarów i typu obiektów) odróżnić obraz bazowy strony od doklejonej nakładki.
* Jak pobierać i analizować pliki z odizolowanego środowiska testowego bez dostępu do internetu (np. przez lokalny serwer HTTP w Pythonie lub `scp`).

## Błędy projektowe

* **Nieprawidłowa redakcja dokumentu:** Poufne dane zostały jedynie przykryte inną grafiką na wierzchu, zamiast zostać trwale usunięte ze struktury pliku przed publikacją.

## Jak to naprawić (Mitigation)

* Do usuwania poufnych informacji używać dedykowanych narzędzi do trwałej redakcji (np. funkcja *Redact* w Adobe Acrobat), które usuwają właściwe dane z pliku, a nie tylko zasłaniają je wizualnie.
* Przed udostępnieniem dokumentu spłaszczyć strony do jednego obrazu (rasteryzacja) i zapisać ponownie jako nowy plik PDF, aby wyeliminować ukryte warstwy.
