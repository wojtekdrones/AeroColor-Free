<p align="center"><img src="media/logo.png" width="72" alt="AeroColor"></p>

<h1 align="center">AeroColor Free</h1>
<p align="center">Popraw kolory, ustabilizuj i wykadruj nagrania z telefonu, kamery lub drona. Film zostaje na Twoim urządzeniu.</p>

<p align="center">
  <a href="https://github.com/wojtekdrones/AeroColor-Free/releases/download/v1.4.0/AeroColor-Setup.exe"><img src="media/windows-pl.svg" height="46" alt="Pobierz na Windows x64"></a>
  &nbsp;
  <a href="https://aerocolor-fpv.slopedhouse10.chatgpt.site/"><img src="media/demo-pl.svg" height="46" alt="Wypróbuj w przeglądarce"></a>
</p>

<p align="center"><a href="README.md">English</a> &nbsp; · &nbsp; <a href="https://github.com/wojtekdrones/AeroColor-Free/releases">Wydania</a> &nbsp; · &nbsp; <a href="https://github.com/wojtekdrones/AeroColor-Free/issues/new/choose">Zgłoś błąd</a></p>

[![Wbudowane demo przed korekcją i po zastosowaniu stylu Chrome 35](media/comparison.jpg)](https://aerocolor-fpv.slopedhouse10.chatgpt.site/)

*Otwórz demo lotu nad górami w [edytorze](https://aerocolor-fpv.slopedhouse10.chatgpt.site/). Wybierz **Podział** i przeciągnij suwak, żeby porównać oryginał z efektem stylu Chrome 35.*

## Twój pierwszy film

1. **Wgraj film** w formacie MP4 lub MOV o długości do 10 minut. Z karty DJI wybierz oryginalny MP4. Towarzyszący mu plik LRF to kopia podglądowa.
2. **Sprawdź kolory.** Auto-Kolor przeanalizuje klip. Wypróbuj polecany styl, przejrzyj wszystkie 20 presetów lub dodaj własny LUT 3D `.cube`. W razie potrzeby wybierz ręcznie profil wejściowy.
3. **Jeśli obraz drży, włącz stabilizację.** Dla nowych klipów jest domyślnie wyłączona. Zacznij od 50% i obejrzyj fragment w ruchu. Zwiększając siłę, sprawdzaj, ile obrazu znika z brzegów kadru.
4. **Wybierz format i zapisz film.** Zachowaj oryginalny kadr, przygotuj rolkę 9:16 lub wybierz 16:9, 4:5, 1:1 albo 2,39:1. W sekcji **Więcej narzędzi** przytniesz film lub wskażesz obiekt do śledzenia. Kliknij **Eksportuj**, aby zapisać MP4.

<details>
<summary>Zobacz cały edytor</summary>

![Edytor AeroColor Free ze stylami filmowymi i regulacją stabilizacji](media/studio.jpg)

</details>

## Nowości w 1.4.0

- Przełączaj widoki **Oryginał**, **Podział** i **Efekt**. Auto-Kolor wprowadza mniej zmian w dobrze wyważonych scenach i podpowiada style pasujące do nagrania.
- Otwórz **Zaawansowane kolory**. W zakładce **Paleta** zmienisz pojedynczy kolor. **Koła** pozwalają osobno zabarwić cienie, półtony i światła. W zakładce **Zdjęcie** dopasujesz kolory filmu do fotografii JPG, PNG lub WebP do 32 MB i 64 megapikseli.
- Stabilizacja lepiej zachowuje płynność panoram, także gdy na chwilę traci szczegóły obrazu. Korzysta ze zgodnych danych żyroskopu DJI O4 lub Avaty 2. W pozostałych nagraniach, również pionowych z telefonu, śledzi ruch na podstawie obrazu. Po pierwszej analizie możesz regulować siłę bez ponownego skanowania klipu.
- W nagłówku wybierzesz język polski, angielski, niemiecki lub hiszpański. Licencję przeczytasz po polsku i angielsku.

**Zachowaj własny styl.** W sekcji **Moje style** możesz udostępnić plik `.aerolook`. Zawiera ustawienia, ewentualny LUT i statystyki kolorów ze zdjęcia. Sama fotografia, jej nazwa i film zostają na Twoim urządzeniu. Zachowaj oryginalny klip, żeby wrócić do zapisanego projektu.

## Free i Pro

| Funkcja | Free | Pro |
| --- | --- | --- |
| Auto-Kolor, zaawansowane kolory, style, LUT i stabilizacja | Tak | Tak |
| Długość klipu | Do 10 min | Do 10 min |
| Eksport | Do 30 kl./s | Wyższy klatkaż na zgodnym sprzęcie |
| Tempo | 1× | Od 0,25× do 2× co 0,05× |
| Znak wodny | AeroColor Free | Brak |

Tutaj pobierzesz **bezpłatną wersję Free** na Windows. Jeśli masz zaproszenie, wybierz **Kody** w [edytorze internetowym](https://aerocolor-fpv.slopedhouse10.chatgpt.site/). Nie publikuj kodów ani prywatnych linków w zgłoszeniach.

## Instalacja i praca w przeglądarce

- **[Windows x64](https://github.com/wojtekdrones/AeroColor-Free/releases/download/v1.4.0/AeroColor-Setup.exe)** · Wersja beta 1.4.0 wymaga Edge WebView2 Runtime. Instalator jest bez podpisu cyfrowego, więc Windows może wyświetlić ostrzeżenie. [Opis wydania i suma SHA-256](https://github.com/wojtekdrones/AeroColor-Free/releases/tag/v1.4.0).
- **[Przeglądarka](https://aerocolor-fpv.slopedhouse10.chatgpt.site/)** · Otwórz demo w aktualnym Chrome lub Edge z WebGL 2 i WebCodecs. Eksport wymaga obsługi kodowania H.264. Jeśli film HEVC 10-bit się nie otwiera, przekonwertuj kopię do MP4 z H.264 8-bit i dźwiękiem AAC.
- **Prywatność** · Edycja odbywa się lokalnie. Historia nazw plików i zapisane projekty zostają na urządzeniu. Wersja Windows sprawdza aktualizacje przez internet. Sprawdzanie dostępu z zaproszeń też wymaga połączenia.

[Zgłoś błąd](https://github.com/wojtekdrones/AeroColor-Free/issues/new/choose) · [Historia wersji](CHANGELOG.md) · [Warunki](LICENSE.txt) · [Licencje bibliotek](NOTICE.txt)
