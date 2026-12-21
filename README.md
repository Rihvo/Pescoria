<div align="center">

# 🎣 Pescoria

**Gra wędkarska typu clicker / idle na Androida i do przeglądarki.**
Łów ryby minigrą, rozwijaj sprzęt i umiejętności, wysyłaj załogę na wyprawy i wypływaj na morze i ocean.

[![Pobierz APK](https://img.shields.io/badge/Pobierz-APK%20na%20Androida-2ea44f?style=for-the-badge&logo=android&logoColor=white)](../../releases/latest/download/Pescoria.apk)
![Platforma](https://img.shields.io/badge/platforma-Android%20%7C%20przegl%C4%85darka-blue?style=flat-square)
![Offline](https://img.shields.io/badge/dzia%C5%82a-offline-orange?style=flat-square)
![Bez reklam](https://img.shields.io/badge/reklamy-brak-success?style=flat-square)

<img src="docs/przeglad.jpg" alt="Pescoria - przegląd ekranów" width="100%">

</div>

---

## O grze

W Pescorii siadasz nad wodą, zarzucasz wędkę i łowisz w minigrze: kliknij pływającą rybkę, gdy znajdzie się w czerwonym kole. Im większa i sprytniejsza ryba, tym trudniej ją utrzymać. Z czasem zdobywasz lepszy sprzęt, odblokowujesz kolejne łowiska, a gra zaczyna przypominać prawdziwe wędkarstwo: ma porę dnia, pogodę, aktywność ryb, modę na przynęty i zużycie sprzętu.

Gra ma być **trudna**. Nic nie mówi wprost, na co biorą ryby. Musisz to wyczuć sam.

### Najważniejsze

- 🗺️ **13 łowisk**, od spokojnego jeziora po Morze Norweskie, Karaiby i Konę na Hawajach. Każde ma własne ryby, godziny brań i zmienną aktywność. Co kilka dni jedno łowisko "rusza", a inne zamiera.
- 🐟 **136 gatunków ryb** z realistycznymi wagami i klasami połowu: zwykła, duża, okaz, rzadka. Polskie nazwy, angielskie tylko tam, gdzie polskiej brak.
- 🎣 **7 metod:** spinning, feeder, teleskop, karpiarstwo, mucha, wędka morska i oceaniczna. Własny zestaw z wędki, kołowrotka, żyłki, przyponu i haczyka. Najsłabsze ogniwo decyduje, czy ryba się utrzyma.
- 🪱 **209 przynęt** w kategoriach: naturalne, ziarna, kulki, wabiki, mucha, morskie, oceaniczne. Moda na rodzaj, smak i kolor zmienia się co 1-7 dni.
- 🌳 **Drzewko umiejętności** na 150 punktów, 7 gałęzi.
- 📈 **Poziomy 1-63.** Od 51 każdy poziom to bramka: XP, gwiazdki i okazy na kolejnej mapie oraz opłata. Dostajesz 4 punkty i nowy tytuł.
- ⚓ **Statki:** kuter i jacht, port, ładownia przynęt i ryb. Na morzu sklep jest zamknięty, więc trzeba wszystko kupić przed rejsem.
- 👥 **Wyprawy idle** z załogą, także kutrem i jachtem (bardzo drogie).
- 🃏 **Karty ryb**, rankingi, misje, siatka z naprawami i zużywanie części.
- 📴 **Działa offline**, bez konta, reklam i płatności.

## Zrzuty ekranu

<table>
<tr>
<td align="center"><img src="docs/minigra.jpg" width="240"><br><sub>Minigra: kliknij rybę w kole</sub></td>
<td align="center"><img src="docs/mapy.jpg" width="240"><br><sub>Wybór łowiska i powrót z morza</sub></td>
<td align="center"><img src="docs/sprzet.jpg" width="240"><br><sub>Sprzęt z markami i filtrami</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/rozwoj.jpg" width="240"><br><sub>Poziom 53, bramka i drzewko</sub></td>
<td align="center"><img src="docs/port.jpg" width="240"><br><sub>Wyprawy z załogą</sub></td>
<td align="center"><img src="docs/sklep.jpg" width="240"><br><sub>Sklep: przynęty, sprzęt, statki</sub></td>
</tr>
</table>

## Pobranie i instalacja

1. Otwórz [stronę wydań](../../releases/latest) i pobierz plik **Pescoria.apk** (stały link: `releases/latest/download/Pescoria.apk`).
2. Wyślij go na telefon z Androidem i otwórz.
3. Gdy telefon zapyta, zezwól na instalację z nieznanych źródeł.

To wersja debug, wystarczy do grania. Zapis gry jest w pamięci aplikacji (osobny od wersji w przeglądarce).

## Technologie

| Warstwa | Czego użyto |
|---|---|
| Gra | Jeden plik **HTML + CSS + czysty JavaScript** (bez frameworków), grafika w **Canvas 2D** i **SVG** (modele ryb, przynęty i sprzętu rysowane parametrycznie w kodzie) |
| Zapis | `localStorage` |
| Dźwięk | Web Audio API (syntezowany, bez plików audio) |
| Aplikacja na Androida | **Capacitor 6** (WebView), ikona generowana przez `@capacitor/assets` |
| Budowa APK | **GitHub Actions**: Node 20, Java 17 (Temurin), Gradle |
| Dystrybucja | GitHub Releases ze stałym linkiem do najnowszej wersji |
| Grafika łowisk | Generowana skryptem w **Python / Pillow** |
| Testy | **Playwright** (zrzuty ekranu, sprawdzanie błędów) oraz własny **bot symulujący graczy** do strojenia ekonomii, na przykład tempa zdobywania poziomów |

Gra działa bez internetu. Ładne czcionki są doczytywane z sieci, a offline gra używa czcionek systemowych.

## Struktura projektu

```
├── index.html + *.jpg         gra i obrazki łowisk (kopiowane do www przy budowie)
├── www/                       zapasowa kopia gry (nadpisywana plikami z góry)
├── docs/                      zrzuty ekranu do tego opisu
├── assets/icon.png            ikona aplikacji
├── .github/workflows/         automatyczna budowa APK i wydania
├── capacitor.config.json      ustawienia Capacitor
└── package.json
```

## Licencja

Wszelkie prawa zastrzeżone, o ile autor nie zdecyduje inaczej.
