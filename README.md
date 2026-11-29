<div align="center">

<img src="logo.png" alt="Smart Service" width="160">

# Worx Vision Cloud PLUS (Smart Service)

### Kosiarki Worx Landroid Vision, Vision Cloud i RTK w Home Assistant: sterowanie, mapa RTK, harmonogram i diagnostyka.

<br>

[![Otwórz w HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=SmartServicePL&repository=worx_vision_cloud_plus_github&category=integration)

[![Wersja](https://img.shields.io/github/v/release/SmartServicePL/worx_vision_cloud_plus_github?style=flat-square&label=wersja)](https://github.com/SmartServicePL/worx_vision_cloud_plus_github/releases)
[![HACS](https://img.shields.io/badge/HACS-Default-41bdf5?style=flat-square)](https://hacs.xyz/)
[![Home Assistant](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FSmartServicePL%2Fworx_vision_cloud_plus_github%2Fmain%2Fhacs.json&query=%24.homeassistant&label=Home%20Assistant&color=41bdf5&style=flat-square&logo=homeassistant&logoColor=white)](https://www.home-assistant.io/)

**Polski** · [English](README.en.md)

</div>

---

## Co robi

Integracja korzysta ze społecznościowej biblioteki `pyworxcloud` i dodaje do niej uporządkowaną warstwę encji Home Assistant dla kosiarek Vision.

- **Sterowanie:** natywna encja `lawn_mower` (start, pauza, powrót do stacji), koszenie jednorazowe z czasem pracy, koszeniem krawędzi i eksperymentalnym wyborem stref, przycisk przycinania krawędzi na żądanie.
- **Ustawienia kosiarki:** opóźnienie po deszczu, wydłużenie harmonogramu, powierzchnia i obwód trawnika, odległość od krawędzi (Vision); przełączniki: automatyczna aktualizacja oprogramowania, blokada kosiarki, natywny harmonogram, inteligentne koszenie krawędzi i ochrona jeży. Aktualizacja oprogramowania (OTA) z encji `update`, gdy Worx ją udostępnia.
- **Harmonogram:** podsumowanie, czas następnego zaplanowanego koszenia i kalendarz Home Assistant.
- **Mapa RTK:** kamera z mapą rysowaną z prywatnego API map Worx, ze śladem ostatnich przejazdów, oraz pozycja robota jako `device_tracker`. Opcjonalny sensor adresu RTK (OpenStreetMap Nominatim) jest domyślnie wyłączony.
- **Stan i serwis:** bateria, status, błędy, łączność, gotowość do koszenia, liczniki serwisowe noży i baterii, diagnostyka chmury/MQTT i możliwości oprogramowania. Dzienne statystyki koszenia osobno z chmury i osobno szacowane lokalnie.
- **10 języków:** polski, angielski, niemiecki, francuski, niderlandzki, hiszpański, włoski, szwedzki, norweski (bokmål) i duński. Nazwy encji, stany i opcje są w języku wybranym w Home Assistant; podsumowania harmonogramu, dni tygodnia i wydarzenia kalendarza w języku systemu Home Assistant. Dla innych języków używany jest angielski.

Pełna lista encji: [docs/entities.md](docs/entities.md).

## Wymagania

- kosiarka Worx Landroid Vision / Vision Cloud / RTK;
- konto w aplikacji Worx Landroid (ten sam e-mail i hasło);
- Home Assistant w wersji podanej na znaczku wyżej lub nowszej.

## Instalacja

### HACS

1. Kliknij **Otwórz w HACS** (przycisk wyżej) albo wyszukaj w HACS **Worx Vision Cloud PLUS**.
2. Zainstaluj integrację i uruchom ponownie Home Assistant.

### Ręcznie

1. Skopiuj katalog `custom_components/worx_vision_cloud` do `/config/custom_components/worx_vision_cloud`.
2. Uruchom ponownie Home Assistant.

## Konfiguracja

1. **Ustawienia** → **Urządzenia i usługi** → **Dodaj integrację** → **Worx Vision Cloud PLUS**.
2. Podaj e-mail i hasło takie jak w aplikacji Worx Landroid oraz chmurę: `worx`, `kress` albo `landxcape`. Weryfikację SSL większość osób powinna zostawić włączoną.
3. Encje surowych danych (do diagnostyki, domyślnie wyłączone) włączysz później przyciskiem **Konfiguruj** na karcie integracji.

Interwały serwisowe to osobne encje `number` dla każdej kosiarki: noże co określoną liczbę godzin (domyślnie 100 h), opcjonalnie co określoną liczbę dni (domyślnie wyłączone), bateria co określoną liczbę cykli ładowania (domyślnie 500). Wiki Worx podaje wymianę noży w kosiarkach Vision mniej więcej co 100–200 godzin pracy albo co 1–2 miesiące; dopasuj interwały do swojej kosiarki i trawnika.

### Automatyzacje

Blueprint inteligentnego harmonogramu koszenia jest w osobnym repozytorium [worx_vision_cloud_plus_automation](https://github.com/SmartServicePL/worx_vision_cloud_plus_automation), razem z instrukcją i przyciskiem importu **My Home Assistant**.

### Harmonogram i statystyki koszenia

„Następne zaplanowane koszenie” to czas najbliższego włączonego okna w natywnym harmonogramie tygodniowym kosiarki. Encja jest niedostępna, gdy harmonogram jest wyłączony albo wstrzymany trybem imprezy. Nie przewiduje startów z automatyzacji Home Assistant.

Worx podaje `area_mowed` jako narastający licznik skoszonej powierzchni, a nie „skoszono dziś”. Integracja zapamiętuje stan licznika o północy i pokazuje osobno:

- **Łączna skoszona powierzchnia** — licznik Worx bez zmian;
- **Skoszono dziś (chmura)** — dzisiejszy przyrost licznika;
- **Postęp dzienny (chmura)** — dzienny przyrost z chmury podzielony przez powierzchnię trawnika;
- **Szacowana powierzchnia/postęp** — lokalnie zmierzony czas pracy noży pomnożony przez długoterminową wydajność kosiarki.

Dane z chmury odświeżają się, gdy `pyworxcloud` odświeża dane (co 5–10 minut), z zapasowym odświeżeniem co 15 minut, ale mogą się spóźniać, bo prywatny serwer Worx bywa nieaktualny. Wartości szacowane zmieniają się w trakcie pracy, ale są szacunkiem, nie pomiarem. Powierzchnia skoszona obejmuje nakładające się przejazdy, więc może przekroczyć powierzchnię trawnika. Pierwszego dnia po instalacji bieżący licznik staje się punktem odniesienia, a dzienna wartość z chmury startuje od zera.

### Mapa RTK

Dla zgodnych kosiarek Vision Cloud / RTK integracja próbuje odczytać prywatny serwer map Worx i rysuje mapę jako kamerę Home Assistant (SVG). Mapa może zawierać granicę koszenia, obszary wyłączone, znaczniki i stację (gdy są dostępne), bieżącą pozycję robota i ślad ostatnich przejazdów przechowywany w pamięci Home Assistant.

Sensor bieżącej strefy ustala strefę z pozycji RTK na wielokątach trawnika. Kamera mapy podaje osobno atrybuty `current_zone_*` i `first_zone_*`, żeby pierwszej skonfigurowanej strefy nie mylić z bieżącym położeniem robota.

Mapa nie jest strumieniem wideo. Odświeża się, gdy Home Assistant dostanie nowe dane z chmury Worx albo gdy integracja odświeży dane z API.

Przykład karty z mapą RTK: [docs/dashboard-card-example.yaml](docs/dashboard-card-example.yaml).

### Adres RTK

Sensor **Adres RTK** jest domyślnie wyłączony. Po włączeniu wysyła zaokrąglone współrzędne kosiarki do OpenStreetMap Nominatim i przechowuje wynik przez 24 godziny.

> **Prywatność:** włącz ten sensor tylko wtedy, gdy zgadzasz się na wysyłanie przybliżonych współrzędnych kosiarki do usługi wyszukiwania adresów. Współrzędne RTK mogą zdradzić położenie domu lub ogrodu. Zapytania są zaokrąglane, buforowane i ograniczane, żeby nie obciążać publicznej usługi Nominatim.

## Prywatność i zgłaszanie błędów

Mapy RTK i adresy mogą zawierać dokładny kształt ogrodu i współrzędne. Nie publikuj zrzutów pamięci, plików `.storage` Home Assistant, tokenów, numerów seryjnych, surowych odpowiedzi API ani zrzutów ekranu z dokładnym położeniem. Przed zgłoszeniem usuń dane prywatne z logów i zrzutów. Zobacz [SECURITY.md](SECURITY.md).

Do zgłoszenia najlepiej dołączyć plik z **Pobierz diagnostykę** na stronie integracji albo urządzenia. Zawiera stan kosiarki, surowe dane z chmury i dane produktu, bez danych logowania, numerów seryjnych, UUID, adresów MAC, danych MQTT, pozycji RTK i wszystkich współrzędnych; mapa RTK jest zredukowana do liczby granic i stref. Opcjonalne encje surowych danych nigdy nie pokazują pozycji RTK ani innych współrzędnych.

## Ograniczenia

- API chmury Worx / Positec nie jest oficjalnie publiczne. Część używanych tu adresów poznano metodą inżynierii wstecznej i mogą zmienić się bez zapowiedzi. To nieoficjalna integracja, nie oprogramowanie Worx.
- Wybór stref działa pewnie tylko tam, gdzie obsługuje go protokół kosiarki. Starsze kosiarki z przewodem granicznym przyjmują jedną strefę. Część oprogramowania Vision/RTK, w tym zgłoszone WR312E 3.46.x, ignoruje numery stref w dostępnym poleceniu MQTT koszenia jednorazowego, choć oficjalna aplikacja wybiera strefy inną, nieujawnioną drogą. Dlatego wybór stref dla Vision/RTK jest eksperymentalny: pusty wybór uruchamia zwykłe koszenie wszystkich stref, a po wysłaniu stref do kosiarki Vision/RTK integracja zapisuje ostrzeżenie w logu Home Assistant.
- Chmura nie podaje pewnej informacji, czy postój na ładowanie to przerwa, czy koniec całego cyklu koszenia. Dlatego integracja nie ma sensora „koszenie zakończone”.

## Wsparcie

- Błędy i pomysły: [zgłoszenia na GitHubie](https://github.com/SmartServicePL/worx_vision_cloud_plus_github/issues).
- Kontakt: [kontakt.smart.service@gmail.com](mailto:kontakt.smart.service@gmail.com)
- Jeśli integracja Ci pomaga, możesz wesprzeć Smart Service: [Revolut](https://revolut.me/smartserwis)
- Pełna lista zmian: [CHANGELOG.md](CHANGELOG.md) · Współpraca: [CONTRIBUTING.md](CONTRIBUTING.md)

## Podziękowania, znaki towarowe i licencja

- Korzysta z biblioteki [`pyworxcloud`](https://github.com/MTrab/pyworxcloud).
- Tłumaczenia (fr, de, nl, es, it, sv, nb, da) i lokalizacja: [@ADNPolymerase](https://github.com/ADNPolymerase).
- Worx, Landroid, Kress i LandXcape są znakami towarowymi ich właścicieli. Integracja nie jest związana z Worx ani Positec.
- Kod jest udostępniony na licencji [MIT](LICENSE).

---

<div align="center">

**[smartservice.net.pl](https://smartservice.net.pl)** · [kontakt.smart.service@gmail.com](mailto:kontakt.smart.service@gmail.com)

<sub>Licencja MIT. © Smart Service Tczew i współtwórcy.</sub>

</div>
