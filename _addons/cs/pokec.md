---
title: Pokec
slug: pokec
ref: pokec
order: 1
status: released
version: 1.26.0
tagline: Šeptání jako opravdové konverzace – seznam konverzací, celá historie a náhledy zpráv, jako záložka v chatu nebo plovoucí okno.
logo: /assets/img/pokec-logo.png
banner: /assets/img/pokec-banner.jpg
curseforge: https://www.curseforge.com/projects/1883150
github_download: https://github.com/Tami68/Pokec-download
---
**Pokec udělá z šeptání moderní messenger.** Anglicky a na CurseForge se jmenuje **WhisperPal**.

Každý, s kým si šeptáš, má svou konverzaci s celou historií, která zůstává uložená i po odhlášení. V jednom seznamu vidíš nepřečtené zprávy, stav online a barvy povolání a můžeš hned odpovědět.

## Funkce
- Seznam konverzací s počtem nepřečtených zpráv, stavem online a barvami povolání. Když se přítel odhlásí, tečka online zhasne.
- Celá historie každé konverzace, uložená i po odhlášení: 30 dní, 90 dní nebo napořád.
- Emoji a smajlíci se ukazují jako obrázky, v řádku pro psaní je malý výběr smajlíků.
- Pokec můžeš mít jako záložku v chatu (vedle General) nebo jako plovoucí okno, které přesuneš kamkoli.
- Okno zmenšíš do malé bubliny s obálkou a přetáhneš ji, kam chceš.
- Náhledy zpráv: nová zpráva se ukáže jako krátký náhled vedle bubliny. Okno nevyskočí a nevyruší tě. Když je Pokec zavřený, náhled se ukáže vedle tlačítka u minimapy.
- Kliknutím na náhled otevřeš konverzaci a odpovíš. Náhledy přetáhneš, kam chceš, a kolečkem myši změníš jejich velikost.
- Bubliny s lootem: když máš otevřenou záložku Pokec, vidíš svůj loot jako malé bubliny s popisem předmětu a odkazem. Místo, velikost, kvalitu předmětů i počet si nastavíš.
- Nepřečtené konverzace jsou v seznamu nahoře a konverzace se otevře na první nepřečtené zprávě.
- Pokec se otevře v konverzaci, kterou jsi měla naposledy.
- Šeptej z menu hráče nebo odpověz tak, jak jsi zvyklá, a konverzace se otevře v Pokecu.
- Šeptání přes Battle.net, přátelé, členové guildy a skupiny.
- **Skupinové chaty (beta):** soukromé chaty až pro 10 hráčů. Všichni ve skupině potřebují Pokec 1.26.0 nebo novější. Ještě je testujeme, takže se můžou měnit a mít chyby. Budu ráda za zpětnou vazbu.
- Předměty z tašek a questy pošleš jako klikací odkazy, stejně jako v běžném chatu.
- Zprávy, které schoval herní filtr sprostých slov, zobrazíš kliknutím na „Show Message“.
- Pravým kliknutím na konverzaci pozveš hráče do party, přidáš si ho do přátel, nebo chat připneš, ztlumíš, skryješ či smažeš.
- Hlavička ukazuje level, povolání a zónu, pokud jsou známé, a jestli druhý hráč používá Pokec taky.
- Zvuk zprávy si vybereš z krátkých pípnutí a cvaknutí.
- Tři vzhledy: Classic Blizzard, Simple modern a Messenger.
- Zprávu nebo jméno hráče zkopíruješ přes pravé tlačítko myši.
- Krátký průvodce pro nové hráče, kdykoli znovu přes `/pokec guide`.
- Nastavení v Options > AddOns, u každé volby nápověda po najetí myší.
- Rozhraní v angličtině a češtině.

## Příkazy
Místo `/pokec` můžeš psát i `/wp` nebo `/whisperpal`.

- `/pokec` – otevře nebo zavře Pokec
- `/pokec jméno` – otevře konverzaci s hráčem
- `/pokec config` – nastavení
- `/pokec guide` – krátký průvodce
- `/pokec minimap` – ukáže nebo skryje tlačítko u minimapy
- `/pokec about` – o addonu, zpětná vazba a podpora
- `/pokec help` – všechny příkazy

Pokec má potřebné knihovny v sobě (LibStub, CallbackHandler, LibDataBroker, LibDBIcon, LibSharedMedia, LibDeflate). Nic dalšího instalovat nemusíš.

## Zpětná vazba
Našla jsi chybu nebo máš nápad? Napiš komentář na CurseForge nebo e-mail na addon.maker.feedback@gmail.com.

**Líbí se ti moje práce?** [Kup mi Ko-fi](https://ko-fi.com/X8U72CHIDE). Moc děkuju!

## Changelog

### 1.26.0 <small>2. 1. 2027</small>
**Po aktualizaci hru úplně vypni a znovu zapni** (`/reload` nestačí, přibyly nové soubory).

Konverzace zůstanou a při prvním odhlášení se převedou na nový způsob ukládání. Starší verze addonu převedenou historii nepřečtou.

**Nové**

- **Skupinové chaty (beta):** soukromé chaty až pro 10 hráčů, každý má svou barvu textu. Všichni ve skupině potřebují verzi 1.26.0 nebo novější. Ještě je testujeme, budu ráda za zpětnou vazbu.
- **Krátký průvodce** pro nové hráče, kdykoli znovu přes `/pokec guide`, a **nastavení rozdělené do záložek**.
- **Bubliny s lootem:** vidíš svůj loot, i když máš otevřenou záložku Pokec. Místo, velikost, kvalitu předmětů i počet si nastavíš.
- **Emoji a smajlíci** se ukazují jako obrázky, v řádku pro psaní je výběr smajlíků.
- **Kopírování** zprávy nebo jména hráče přes pravé tlačítko myši. Okénko se po Ctrl+C (na Macu Cmd+C) samo zavře.

**Vylepšeno**

- **Delší historie:** víc než 300 zpráv v konverzaci, uložených 30 dní, 90 dní nebo napořád. Uložený soubor je komprimovaný.
- **Přátelé z Battle.netu:** když hrajete oba, jdou zprávy jako šepot na postavu, jinak přes Battle.net. Všechno je v jedné konverzaci.
- **Nepřečtené zprávy** jsou v seznamu nahoře a konverzace se otevře na první nepřečtené.
- **Barvy textu** jako ve hře: šepot růžový, Battle.net tyrkysový. Můžeš si je změnit.
- **Příkazy chatu** (`/w`, `/r`, `/g`, `/p`, `/1`…) fungují i v řádku Pokecu. Šepot napsaný v herním chatu tam může zůstat, pokud chceš.
- **Když hra zamkne chat pro addony** (třeba na battlegroundu), zprávy počkají a odešlou se potom.
- **Náhledům zpráv** změníš velikost kolečkem myši.
- **Kliknutí mimo okno** vrátí klávesnici hře.
- **Nižší hlavička chatu** s ikonkami pro WoW a Battle.net přátele.
- **Název:** anglicky se addon jmenuje už jen WhisperPal.

**Opraveno**

- Zprávy z Battle.netu se už neztratí, když hra hned neřekne, od koho jsou.
- Když označíš hráče druhé frakce nebo klikneš na jeho jméno, už se nic neotevře.

### 1.25.7 <small>30. 12. 2026</small>
**Vylepšeno**

- **Nový anglický název: WhisperPal.** Česky zůstává Pokec. Vedle `/pokec` fungují i `/wp` a `/whisperpal`, konverzace a nastavení zůstávají.

**Opraveno**

- **Jména ze dvou slov:** hráč zapsaný s pomlčkou („Anna-Bell“) už nedostane druhou, prázdnou konverzaci s falešným upozorněním, že zpráva možná nedošla. Existující dvojice se spojí.

### 1.25.6 <small>29. 12. 2026</small>
**Vylepšeno**

- **Kdo má Pokec:** hlavička konverzace ukazuje, jestli druhý hráč používá Pokec (vypneš v nastavení).
- **Hlavička:** level, povolání, poslední známá zóna a offline. Battle.net přátelé pod jménem postavy, i se stavem AFK, zaneprázdněn nebo „v aplikaci Battle.net“.
- **Pravý klik na konverzaci:** Pozvat do party a Přidat jako WoW přítele.
- **Nastavení:** zeslabení při pohybu se teď nastavuje jako průhlednost okna (tvoje hodnota zůstává).
- **Texty:** „Smazat historii“ je teď „Smazat chat“, srozumitelnější angličtina.

**Opraveno**

- **Nepotvrzené zprávy:** zpráva, kterou hra nepotvrdila, už nezmizí beze slova. Když se Battle.net přítel právě odhlásil, počkají na něj všechny zprávy.
- **Jména:** jiná velká písmena nebo diakritika už nezaloží druhou konverzaci, jména ze dvou slov jdou najít a napsat jim.
- **Nabídka u jména a /who:** nabídka u jména v chatu už po zavření nic neblokuje v boji a tvoje vlastní /who Pokec nechává být.
- **Menší zátěž:** seznam přátel a guildy se čte jen jednou místo několikrát.

### 1.25.5 <small>29. 12. 2026</small>
**Opraveno**

- **Zvuk upozornění:** když zvuk šeptání přehraje jiný addon (třeba ElvUI), Pokec už ho nepřehrává, a naopak. Když vybraný zvuk nejde přehrát, zkusí Pokec vestavěný zvuk šeptání.
- **Bublina:** kliknutí otevře konverzaci s nejstarší nepřečtenou zprávou, stejně jako tlačítko u minimapy. Seznam se posune na otevřenou konverzaci.

### 1.25.4 <small>29. 12. 2026</small>
**Vylepšeno**

- **Jména v chatu:** levý klik na jméno hráče otevře malou nabídku: šeptat, zaměřit (mimo boj), pozvat do skupiny.
- **Tlačítko u minimapy:** když máš nepřečtené zprávy, otevře konverzaci s nejstarší z nich.
- **AFK:** oranžová tečka u přátel a členů guildy, kteří jsou pryč. Jejich AFK odpověď se ukáže jen jednou a krátce.
- **Záložka v chatu:** obálka a celý název se vždy vejdou, obálka ukazuje počet nepřečtených zpráv.
- **Dlouhá jména** v seznamu konverzací zůstanou celá i v úzkém okně (čas se posune dolů, menší písmo nebo dva řádky).
- **Náhledy zpráv:** když máš Pokec jako záložku, přesuneš je kamkoli (nastavení → Přesunout, pravý klik = zpět nad chat).
- **Nastavení:** verze v patičce. „Opustit řádek po odeslání“ je ve výchozím stavu zapnuté. Nepoužívaný řádek chatu je vždy skrytý (volba zmizela).
- **Vzhled Messenger:** tenčí patička pod seznamem konverzací.

**Opraveno**

- Smazaná konverzace se už po dalším Enteru znovu neotevře.
- V chatu se už neukazuje řádek „1 Player Total“.
- U počtu nepřečtených zpráv už není bílá tečka.

### 1.25.3 <small>26. 12. 2026</small>
**Opraveno**

- **Odkazy:** několik odkazů na předměty vložených za sebou se zase odešle, dlouhá zpráva se dělí jen mezi nimi.
- **Skrytý chat:** žádné chyby, když hra před addony chat schová (některé souboje s bossy). Šeptání, které Pokec nemůže přečíst, zůstane v hlavním chatu.

### 1.25.2 <small>26. 12. 2026</small>
**Opraveno**

- **Konverzace podle postavy:** šeptání s hráči, kteří nejsou tvoji přátelé, se zase ukazuje jen u postavy, která ho měla. Konverzace s WoW a Battle.net přáteli zůstávají společné pro všechny postavy. Dosavadní se rozdělí podle postavy, která odpovídala.

### 1.25.1 <small>23. 12. 2026</small>
**Vylepšeno**

- **Jedna konverzace na hráče:** stejná konverzace na všech tvých postavách, u zpráv z jiné postavy je vidět její jméno. Konverzace rozdělené podle postav se sloučí.

**Opraveno**

- Přátelé sdílení pro celý WoW účet se už neukazují jako Battle.net přátelé: odpovědi jim dojdou a mají značku přítele (F).

### 1.25.0 <small>23. 12. 2026</small>
**Vylepšeno**

- **Tři vzhledy:** Classic Blizzard, Simple modern a Messenger (zaoblené okno, vlastní písmo). Vybereš v nastavení.
- **Battle.net přátelé:** šeptání z postavy, kterou Battle.net přítel hraje, jde do vaší jedné Battle.net konverzace i se jménem postavy.
- **Náhled zprávy:** kliknutí otevře konverzaci s tím, kdo psal.

### 1.24.4 <small>21. 12. 2026</small>
**Vylepšeno**

- **Konverzace podle postavy:** šeptání zůstává u postavy, která ho měla, Battle.net konverzace jsou na všech postavách. Dosavadní konverzace se ukazují na všech postavách, dokud v okně po přihlášení nevybereš, ke které postavě patří.

### 1.24.3 <small>20. 12. 2026</small>
**Vylepšeno**

- **Velikost textu:** nový posuvník v nastavení pro zprávy a řádek pro psaní (10–24, výchozí 14), v záložce chatu i v plovoucím okně.

**Opraveno**

- Přepnutí na záložku Pokecu (tlačítko u minimapy, tvoje klávesa pro Pokec) už pod sebou nenechá viset jinou záložku, takže se texty nemíchají.

### 1.24.2 <small>20. 12. 2026</small>
**Vylepšeno**

- **Opustit řádek po odeslání:** nové nastavení. Zapnuto: Enter odešle a klávesy se hned vrátí hře. Vypnuto (výchozí): zůstaneš v řádku.
- **Opustit řádek v boji:** nové nastavení. Zapnuto (výchozí): boj vrátí klávesnici tvým kouzlům. Vypnuto: píšeš dál, dokud nestiskneš Esc nebo Enter.
- **Seznam konverzací:** vyplní celou výšku (poslední řádek je u okraje useknutý, posuň a uvidíš ho); šipka pro sbalení je v tenké patičce.

**Opraveno**

- Když zaměříš hráče své frakce s prázdným řádkem, klávesnice se uvolní, takže tvoje klávesa pro Pokec otevře konverzaci s ním místo napsání písmene.
- Menu konverzace dole na obrazovce se otevře nahoru a zůstane vždy na obrazovce.
- Typografické apostrofy, uvozovky, pomlčky a „…“ z telefonů a Maců se ukazují jako obyčejné znaky místo čtverečků.

### 1.24.1 <small>19. 12. 2026</small>
**Vylepšeno**

- **Klávesa pro Pokec:** nastavíš si vlastní (výchozí žádná). Otevře a zavře Pokec (v záložce chatu na něj přepne a zpět). Se zaměřeným hráčem své frakce otevře konverzaci s ním.
- **Boj:** když jsi v boji, Pokec pustí klávesnici, aby ti fungovala kouzla. Plovoucí okno se zmenší do bubliny nebo zprůhlední, dokud boj neskončí.
- **Sbalování:** malé šipky sbalí seznam konverzací (šipka dole pod seznamem) a horní lištu konverzace (zůstane jen jméno, pamatuje si to).
- **Barvy textu:** jejich růžová (#FF80FF), tvoje bílá, obě změníš v nastavení. Pravým kliknutím na konverzaci dáš jednomu člověku vlastní barvu.
- **Esc v řádku pro psaní:** v plovoucím okně zmenší Pokec do bubliny (rozepsaná zpráva zůstane), v záložce chatu jen opustí řádek.

**Opraveno**

- Zprávy Battle.net přátelům, kteří jsou offline, počkají a odešlou se, až se přihlásí.
- Odkazy mají barvu, kterou jim dává hra (kvalita předmětu, žlutá u questů …).
- Esc zavře okno nastavení.

### 1.24.0 <small>18. 12. 2026</small>
**Přidáno**

- Plovoucí okno v boji také zprůhlední (stejné nastavení „Při pohybu“ a stejný posuvník). Zase zneprůhlední, když je nad ním myš nebo když píšeš.
- Náhledy zpráv vedle bubliny se teď řadí od bubliny dolů (nahoru jen když je bublina u spodního okraje obrazovky).
- Šeptání Battle.net příteli ze seznamu přátel se otevře v Pokecu, i když s ním ještě nemáš konverzaci.
- Klávesa, kterou si pro Pokec nastavíš, rovnou otevře konverzaci, když máš zaměřeného přátelského hráče. Bez cíle funguje jako dřív.

### 1.23.1 <small>18. 12. 2026</small>
**Opraveno**

- Zavírací tlačítko (X) ve vzhledu Clean modern bylo napůl mimo okno a po najetí myší skočilo dovnitř. Teď zůstává na místě.

### 1.23.0 <small>18. 12. 2026</small>
**Přidáno**

- Esc v řádku pro psaní už nesmaže rozepsanou zprávu.
- Kopírování: webové adresy ve zprávách jsou klikací a čas před zprávou ji zkopíruje. Otevře se malé okno s označeným textem, stiskni Ctrl+C (Cmd+C na Macu).
- Enter odešle a zůstaneš v řádku; Enter na prázdném řádku ho opustí (takže můžeš psát dál bez dalšího Enteru).
- Vzhled Classic Blizzard: herní červené zavírací tlačítko a odpovídající tlačítko pro zmenšení. Úhledná patička s tenkou čarou a odkazem „About“ v obou vzhledech.
- Hráči offline: šeptání, které nejde doručit, počká v konverzaci a odešle se, až se hráč přihlásí (kontrola jednou za minutu a při jeho přihlášení). Po 3 dnech se zahodí. Funguje i pro Battle.net přátele.
- Plovoucí okno: když se při pohybu zmenší do bubliny, po zastavení se vrátí (ne pokud jsi ho zmenšila nebo zavřela sama).
- Plovoucí okno: při pohybu postavy může místo zmenšení do bubliny zprůhlednět (nastavení „Při pohybu“), s posuvníkem, jak moc je vidět skrz.
- Tenké obrysové ikony pro nastavení, smazání, přidání přítele a pozvání do skupiny ve vzhledu Clean modern (v Classic Blizzard herní ikony). Víc místa pro povolání a zónu toho, s kým si píšeš.

**Opraveno**

- Zpráva, kterou hra odmítne odeslat, se vrátí do řádku pro psaní (nebo do upozornění) a neztratí se.
- Dlouhé zprávy se rozdělí do několika šeptání (hra odmítne víc než 255 bajtů: „Chat message limits exceeded“).
- Vzhled Classic Blizzard: plovoucí okno už není průhledné, takže se chat dobře čte.
- Nastavení: pole rychlých odpovědí už nepřetéká přes řádky pod sebou, když máš víc řádků.
- Režim záložky v chatu: nová zpráva už nepřepne tvou záložku chatu na Pokec. Stačí náhled a blikající záložka.
- Režim záložky v chatu: nepřečtené zprávy se počítají, i když je vepředu jiná záložka, a vynulují se, když otevřeš záložku Pokecu.

### 1.22.0 <small>17. 12. 2026</small>
- První veřejná verze.
- Šeptání jako opravdové konverzace: seznam konverzací, celá historie uložená i po odhlášení, nepřečtené zprávy, stav online a barvy povolání.
- Pokec jako záložka v chatu nebo plovoucí okno. Okno se dá zmenšit do malé bubliny.
- Náhledy zpráv: nová zpráva se ukáže jako krátký náhled vedle bubliny (nebo vedle tlačítka u minimapy, když je Pokec zavřený). Okno samo nikdy nevyskočí.
- Pokec se otevře v konverzaci, kterou jsi měla naposledy.
- Šeptání přes Battle.net, přátelé, členové guildy a skupiny.
- Shift+klik na předmět nebo quest ho pošle jako klikací odkaz.
- Zprávy schované herním filtrem sprostých slov zobrazíš kliknutím na „Show Message“.
- Zvuk zprávy si vybereš z krátkých pípnutí a cvaknutí.
- Dva vzhledy (Clean modern nebo Classic Blizzard), rozhraní v angličtině a češtině.
