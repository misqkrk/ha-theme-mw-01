# mw_01 - ciemny motyw do Home Assistanta

[English](README.md) | **Polski**

Spokojny, prawie czarny motyw z beżowym akcentem, płaskimi półprzezroczystymi kartami i delikatną kolorową poświatą w tle.

![Podgląd motywu mw_01](docs/preview.png)

*Podgląd to ilustracja zrobiona z kolorów motywu. Twój panel będzie wyglądał inaczej, zależnie od użytych kart.*

## Co zawiera

- Prawie czarne tło, jasnoszary tekst i jeden beżowy akcent
- Przygaszone kolory stanów - ostrzeżenia i włączone urządzenia widać, ale nie rażą
- Spójny wygląd menu, okien, formularzy, tabel, przełączników i edytorów kodu, nie tylko kart
- Dopasowane style dla [Mushroom](https://github.com/piitaya/lovelace-mushroom) i [Bubble Card](https://github.com/Clooos/Bubble-Card)
- Opcjonalnie rozmycie, podświetlenie kart i gradient menu z [card-mod](https://github.com/thomasloven/lovelace-card-mod)

## Wymagania

- Home Assistant. Motyw powstał i działa na wersji 2026.12, starsze nie były sprawdzane.
- **Tryb ciemny.** Motyw nie ma jasnej wersji.
- Opcjonalnie card-mod do dodatkowych efektów. Reszta działa bez niego.

## Instalacja

### 1. Włącz motywy

W `configuration.yaml` musi być ten wpis. Jeśli go dodajesz, zrestartuj potem Home Assistanta:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

### 2. Dodaj motyw

#### Marketplace albo HACS (zalecane)

[![Otwórz ten motyw w swoim Home Assistancie.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=misqkrk&repository=ha-theme-mw-01&category=theme)

Kliknij przycisk, potwierdź dodanie repozytorium i zainstaluj motyw. W Home Assistancie 2026.11 i nowszym przycisk otwiera Marketplace, a w starszych wersjach HACS. Marketplace wymaga połączonego konta GitHub, żeby dodać repozytorium spoza katalogu.

Jeśli przycisk nie zadziała:

- **Marketplace (2026.11 i nowsze):** wejdź w **Ustawienia > Marketplace > Dodaj z linku**, wklej adres poniżej i zainstaluj motyw.
- **HACS (2026.10 i starsze):** otwórz **HACS > menu z trzema kropkami > Własne repozytoria**, wklej adres, wybierz typ **Motyw** i pobierz **mw_01**.

```text
https://github.com/misqkrk/ha-theme-mw-01
```

#### Ręcznie

Skopiuj [`themes/mw_01.yaml`](themes/mw_01.yaml) do `/config/themes/mw_01/mw_01.yaml`.

### 3. Włącz go

1. Uruchom akcję `frontend.reload_themes` albo zrestartuj Home Assistanta.
2. W swoim profilu wybierz motyw **mw_01**.
3. Ustaw tryb **Ciemny**.

## Dodatki

### Czcionka Manrope

Motyw używa czcionki [Manrope](https://fonts.google.com/specimen/Manrope), a jeśli jej nie ma - Inter albo systemowej. Żeby ją wczytać, dodaj zasób panelu typu **arkusz stylów**:

```text
https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&display=swap
```

Zasób panelu działa tylko na dashboardach. Żeby czcionka była wszędzie, także w ustawieniach, wczytaj ją jako moduł:

1. Utwórz plik `/config/www/mw-theme/mw-font.js`:

```js
const href = "https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700;800&display=swap";
if (!document.querySelector(`link[href="${href}"]`)) {
  const link = document.createElement("link");
  link.rel = "stylesheet";
  link.href = href;
  document.head.append(link);
}
```

2. Dopisz go w `configuration.yaml`, zostawiając moduły, które już masz, i zrestartuj Home Assistanta:

```yaml
frontend:
  themes: !include_dir_merge_named themes
  extra_module_url:
    - /local/mw-theme/mw-font.js
```

W obu przypadkach czcionka jest pobierana z serwerów Google.

### Efekty card-mod

Po instalacji card-mod dochodzi rozmycie kart, podświetlenie po najechaniu, zaokrąglone komunikaty, nagłówki sekcji wielkimi literami oraz gradient i czcionka menu. Żeby działało też w menu bocznym, wczytaj card-mod jako moduł i zrestartuj Home Assistanta:

```yaml
frontend:
  themes: !include_dir_merge_named themes
  extra_module_url:
    - /hacsfiles/lovelace-card-mod/card-mod.js
```

Ścieżka może być inna, zależnie od sposobu instalacji card-mod.

## Zmiana kolorów

Większość kolorów wynika z kilku zmiennych w sekcji **Palette** na początku pliku:

| Zmienna | Domyślnie | Co zmienia |
| --- | --- | --- |
| `mw-accent` | `#c9a98a` | Akcent: aktywne ikony, przełączniki, przyciski |
| `mw-accent-rgb` | `201, 169, 138` | Ten sam akcent w RGB, do przezroczystych odcieni |
| `mw-bg` | `#050505` | Tło, menu boczne i nagłówek |
| `mw-surface` | `#141416` | Okna, tabele i inne powierzchnie |
| `mw-text` | `#e4e4e7` | Główny tekst |
| `mw-text-2` | `#a6a6ab` | Tekst drugorzędny |
| `mw-glass` | `rgba(22, 22, 25, 0.62)` | Półprzezroczyste tło kart |
| `mw-backdrop` | gradient | Poświata w tle |
| `mw-radius` | `12px` | Zaokrąglenie kart, menu i komunikatów |
| `mw-radius-xs`, `-s`, `-m`, `-l` | `6px`, `8px`, `10px`, `16px` | Zaokrąglenie dymków, kontrolek, plakietek i okien |
| `mw-font` | Manrope, Inter, systemowa | Czcionka |

`mw-accent` i `mw-accent-rgb` zmieniaj zawsze razem. Przy pełnej zmianie koloru popraw też odcienie `ha-color-primary-*`.

Aktualizacja nadpisuje plik, więc zachowaj kopię swoich zmian.

## Problemy

- **Białe lub jasne pola:** w profilu nie jest ustawiony tryb **Ciemny**.
- **Brak rozmycia i podświetlenia:** card-mod nie jest zainstalowany albo się nie wczytał.
- **Menu bez gradientu:** wczytaj card-mod przez `extra_module_url`, jak wyżej.
- **Nie widać zmian:** uruchom `frontend.reload_themes` i odśwież przeglądarkę z pominięciem pamięci (Ctrl+Shift+R albo Cmd+Shift+R).

## Licencja

[MIT](LICENSE). Zmiany w wersjach opisuje [changelog](CHANGELOG.md).
