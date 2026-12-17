# RocnikovyProjekt

Elektronická hrací kostka s Arduino Uno a Multifunkčním shieldem, která simuluje hod kostkou s animací, světelnými efekty a zvukem.

# Elektronická hrací kostka s Arduino Uno

## 1. Cíl ročníkového projektu

Cílem mého ročníkového projektu je vytvořit vlastní elektronickou hrací kostku, která bude simulovat hod kostkou pomocí animace na displeji, světelných efektů a zvuku. Projekt je postaven na vývojové desce **Arduino Uno** a nasazeném **Multifunkčním shieldu**, který obsahuje 4místný sedmisegmentový displej, tlačítka, LED diody a aktivní bzučák. Celý program je napsaný v jazyce C++ v prostředí Arduino IDE bez použití externích knihoven. Zařízení je určeno pro hráče stolních her a fanoušky elektroniky, kteří chtějí mít jednoduchou a spolehlivou elektronickou kostku.

## 2. Co má projekt umět

Zařízení podporuje čtyři typy hracích kostek:

* **d6** (klasická šestistěnná kostka)
* **d10** (desetistěnná kostka)
* **d20** (dvacetistěnná kostka)
* **d100** (stostěnná kostka)

**Hlavní funkce projektu:**

* Hod kostkou pomocí tlačítka S1.
* Přepínání mezi jednotlivými typy kostek pomocí tlačítka S2.
* Zobrazování animace kutálení a výsledného čísla na 4místném sedmisegmentovém displeji.
* Realistické zpomalování animace před zastavením kostky.
* Světelná indikace hodu pomocí čtyř LED diod.
* Zvuková odezva přes vestavěný aktivní bzučák.
* Oslavný světelný a zvukový efekt při hodu maximální hodnoty.
* Generování skutečně náhodných čísel podle přesného času stisku tlačítka.

## 3. Použitý hardware a software

### Hardware

| Součástka | Využití |
| ----- | ----- |
| Arduino Uno (ATmega328P) | Hlavní řídicí jednotka |
| Multifunkční shield | Displej, tlačítka, LED diody a bzučák |
| Powerbanka | Přenosné napájení zařízení |
| USB kabel | Napájení a programování |

### Software a programovací prostředí

* **Arduino IDE** – prostředí pro psaní a nahrávání programu do Arduina.
* **C++ (Arduino)** – programovací jazyk použitý v zařízení (bez externích knihoven).
* **GitHub** – ukládání dokumentace, fotografií a zdrojového kódu projektu.

## 4. Popis funkčnosti zařízení

Po zapnutí zařízení se vypnou LED diody i bzučák a na displeji se zobrazí výchozí stav `----`. Program běží v nekonečné smyčce, která neustále obnovuje displej a čeká na stisk tlačítka S1 nebo S2. Kompletní zdrojový kód je uložen přímo v tomto repozitáři.

### Zobrazování na displeji

Displej je připojen přes dva posuvné registry 74HC595, takže k jeho ovládání stačí jen tři piny Arduina. V jeden okamžik svítí vždy jen jedna číslice, ale díky rychlému přepínání (multiplexování) lidské oko vnímá celý údaj najednou.

### Hod kostkou a animace

Po stisku tlačítka S1 se vygeneruje nová náhodná hodnota pomocí času v mikrosekundách (`micros()`). Následně proběhne animace o 14 krocích, která postupně zpomaluje, aby napodobila kutálení skutečné kostky. Během animace postupně blikají LED diody a bzučák krátce cvaká.

### Přepínání typu kostky a oslava maxima

Tlačítkem S2 lze kdykoliv přepnout typ kostky (`d6`, `d10`, `d20`, `d100`), přičemž se zvolený typ krátce zobrazí na displeji (např. `d 20`). Pokud při hodu padne nejvyšší možná hodnota, zařízení přehraje oslavné dvojité pípnutí a zabliká všemi čtyřmi LED diodami najednou.

## 5. Postup realizace projektu

### Seznámení s hardwarem

Nejprve jsem nasadil Multifunkční shield na Arduino Uno a zkontroloval zapojení pinů. Poté jsem si připravil základní program v Arduino IDE a vyzkoušel ovládání LED diod a bzučáku.

### Ovládání displeje

Dalším krokem bylo zprovoznění 4místného sedmisegmentového displeje. Připravil jsem bitové masky pro jednotlivé číslice a vytvořil funkci pro multiplexování displeje.

### Přidání tlačítek a náhodného generování

Následně jsem přidal obsluhu tlačítek S1 a S2 s využitím interních pull-up rezistorů. Doplnil jsem generování náhodných čísel a přepínání mezi čtyřmi typy kostek.

### Animace a zvukové efekty

Dalším vylepšením byla samotná animace hodu. Přidal jsem postupné zpomalování, blikání LED diod, cvakání bzučáku a speciální efekt pro případ, kdy padne maximální hodnota.

### Testování a úpravy

Nakonec jsem celé zařízení otestoval na reálném hardwaru. Doladil jsem chování tlačítek při delším podržení a ztlumil hlasitý bzučák kouskem izolepy.

## 6. Problémy během realizace a jejich řešení

Během vývoje jsem narazil na několik problémů.

### Problém s nahráváním na Linuxu

Při nahrávání programu do Arduina se objevovala chyba *Permission denied*, protože běžný uživatel nemá výchozí oprávnění pro zápis na sériový port. Problém se podařilo vyřešit přidáním uživatele do skupiny `dialout`.

### Problém s bzučákem

Bzučák na shieldu má obrácenou logiku (Active LOW), takže po zapnutí okamžitě nepřetržitě pískal. Řešením bylo nastavit pin bzučáku na `HIGH` ještě před jeho přepnutím do režimu `OUTPUT`.

### Problém se zhasínáním displeje

Při použití běžné funkce `delay()` se procesor zastavil a displej přestal správně svítit. Proto jsem vytvořil vlastní funkci s časovačem `millis()`, která během čekání displej neustále překresluje.

### Problém se stejnými čísly po resetu

Po každém restartu Arduina padala stejná posloupnost čísel. Řešením bylo přidat funkci `randomSeed(micros())` přímo při stisku tlačítka S1.

### Problém s podržením tlačítka a zkratem

Při delším podržení tlačítka se spouštělo více hodů za sebou, což jsem vyřešil přidáním čekací smyčky na uvolnění tlačítka. Zároveň jsem na kovový kryt USB konektoru nalepil kousek izolační pásky, aby se ho nedotýkaly spodní kontakty shieldu.

## 7. Cenová rozvaha

Následující tabulka obsahuje orientační ceny použitých součástek. Přesné ceny se mohou lišit podle prodejce a data nákupu.

| Součástka | Orientační cena |
| ----- | ----- |
| Arduino Uno | 200 Kč |
| Multifunkční shield | 100 Kč |
| USB kabel | 50 Kč |
| Powerbanka | 300 Kč |
| **Celkem** | **650 Kč** |

Poznámka: Jedná se o orientační rozpočet, nikoliv o ověřené účtenkové ceny. Powerbanka a USB kabel mohou být již dostupné, takže skutečné dodatečné náklady mohou být nižší.

## 8. Současný stav projektu

V současnosti je funkční kompletní verze elektronické hrací kostky. Zařízení dokáže:

* Spustit se ihned po připojení napájení.
* Házet kostkou s plynulou zpomalující animací.
* Přepínat mezi kostkami d6, d10, d20 a d100.
* Doprovázet hod světelnými efekty na LED diodách a zvukem bzučáku.
* Přehrát oslavný efekt při hodu maximální hodnoty.
* Fungovat zcela bez externích knihoven.

Projekt je naprogramovaný v jazyce C++ v Arduino IDE a spouští se automaticky po zapnutí Arduina.

## 9. Možná budoucí vylepšení

Do budoucna bych chtěl projekt dále rozšířit například o:

* Tichý režim (Mute) ovládaný volným tlačítkem S3.
* Možnost hodu dvěma kostkami najednou se zobrazením obou výsledků na displeji.
* Reset displeje zpět do výchozího stavu `----`.
* Vytvoření 3D tištěné krabičky pro lepší ochranu elektroniky.

## 10. Fotodokumentace a video ukázka

### Sestavené zařízení v provozu

![Sestavené Arduino Uno s Multifunkčním shieldem a napájením z powerbanky](<img width="4096" height="3070" alt="957929817_2152621912127283_5167323347498150143_n" src="https://github.com/user-attachments/assets/1ba46d59-f8e5-44dc-a7cf-90b107ec908f" />
)

### Detail displeje při přepnutí typu kostky (d20)

![Detail 7segmentového displeje se zobrazeným typem kostky d20](![Uploading 957929817_2152621912127283_5167323347498150143_n.jpg…]()
<img width="3024" height="4025" alt="958895289_2218472655547867_6107492480248128026_n" src="https://github.com/user-attachments/assets/963b4d6f-c741-4d71-a1ac-32c780008a04" />
)

### Video ukázka funkčnosti

Ukázka přepnutí typu kostky, animace kutálení s LED diodami, zvukové odezvy bzučáku a zobrazení výsledku hodu:

[Přehrát video ukázku funkčnosti (MP4)](media/video_ukazka.mp4)

## 11. Použité zdroje

* ARDUINO. *Arduino Documentation – Language Reference* [online]. Dostupné z: https://docs.arduino.cc/language-reference/ [cit. 17. 12. 2026].
* ARDUINO. *Arduino Uno Rev3 – Hardware Documentation* [online]. Dostupné z: https://docs.arduino.cc/hardware/uno-rev3/ [cit. 17. 12. 2026].
* COHESIVE COMPUTING. *Arduino Multi Function Shield Projects & Pinout* [online]. Dostupné z: https://www.cohesivecomputing.co.uk/hackatronics/arduino-multi-function-shield/ [cit. 17. 12. 2026].
* GOOGLE. *Gemini* [online]. Dostupné z: https://gemini.google.com/ [cit. 17. 12. 2026]. Využito jako pomocný nástroj při tvorbě programu, řešení problémů a přípravě dokumentace.

## 12. Poděkování

Velké poděkování patří mému bráchovi za pomoc, podporu a rady při realizaci projektu. Při vývoji jsem také využíval pomoc AI asistenta při řešení programovacích problémů a přípravě dokumentace. Vlastní realizace zahrnovala sestavení zařízení, nastavení hardwaru, testování displeje, úpravy programu a řešení problémů během vývoje.
