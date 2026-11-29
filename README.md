# Symulacja uderzenia asteroidy

Symulacja skutków uderzenia asteroidy w miasto, oparta na modelu Collinsa i in. (2005), *Earth Impact Effects Program*. Liczy energię, krater, kulę ognia, promieniowanie cieplne, wstrząsy sejsmiczne, wyrzut, falę uderzeniową oraz straty wśród ludności. Ofiary są liczone modelem Rumpf i in. (2017).

## Pobieranie

* **Plik wykonywalny (Windows):** [https://github.com/D4mianooo/tul-simulation/releases/tag/0.1](https://github.com/D4mianooo/tul-simulation/releases/tag/v1.0). Pobierz plik ZIP, rozpakuj cały folder i uruchom plik `.exe`.
* **Kod źródłowy:** [https://github.com/D4mianooo/tul-simulation](https://github.com/D4mianooo/tul-simulation)

## Wymagania

* Unity **6000.6.6f1**
* Projekt nie wymaga instalowania dodatkowych bibliotek. Biblioteka wykresów XCharts jest dołączona do projektu w folderze `Packages` i wczytuje się automatycznie.

## Panel parametrów (lewa strona)

Można w nim wybrać gotowy scenariusz albo ustawić parametry ręcznie.

**Scenariusze:** Chelyabinsk Meteor, Tunguska Event, Barringer Crater, Reference case (Impact: Earth!), Custom Simulation.

**Parametry:** materiał, średnica (w metrach lub kilometrach), masa, gęstość, prędkość, kąt uderzenia i rodzaj podłoża.

Wartości spoza zakresu modelu są automatycznie przycinane:

|Parametr|Zakres|
|-|-|
|Średnica|20–1000 m|
|Gęstość|1000–8000 kg/m³|
|Prędkość|11–72 km/s|
|Kąt uderzenia|5–90°|

Po każdej zmianie parametrów panel wyników po prawej pokazuje podgląd obliczeń. Uderzenie uruchamia przycisk **Start**.

## Przebieg symulacji

U góry ekranu znajduje się zegar symulacji i przyciski prędkości czasu: **x1**, **x5**, **x20**, **x100**. Przycisk **Powtórz** uruchamia to samo uderzenie od początku.

Po uderzeniu budynki zmieniają kolor w chwili, gdy dociera do nich dane zjawisko:

1. promieniowanie cieplne,
2. wstrząs sejsmiczny,
3. fala uderzeniowa.

## Panele wyników

* **Prawa strona:** „Wyniki symulacji”, „Straty w mieście”, „Dziennik zdarzeń”.
* **Dół ekranu:** „Wykresy” z zakładkami Nadciśnienie, Prędkość fali, Czasy dotarcia, Ciepło, Wstrząsy, Wyrzut, Ofiary.

Panele rozwijają się po najechaniu na nie myszką. Kliknięcie nagłówka przypina panel, żeby został otwarty, a ponowne kliknięcie go odpina.

## Sterowanie kamerą

|Akcja|Sterowanie|
|-|-|
|Rozglądanie się|przytrzymany prawy przycisk myszy|
|Ruch w kierunku patrzenia|W / S / A / D|
|Obrót w lewo / w prawo|Q / E|
|Przybliżanie / oddalanie|kółko myszy|
|Szybszy ruch|przytrzymany Shift|
|Wolniejszy ruch|przytrzymany Ctrl|

Prędkość kamery rośnie z wysokością nad terenem.

