# Renault Laguna III · Carminat TomTom LIVE

**Special NQi 1.0 · Sikeres javítás** · 2026. december 27.

A térkép követi az autót, de időnként elmarad a hangos útmutatás és a célba érkezés felismerése. Az egyik hibás menetben a hangminta megszólalt, miközben az útvonal utasításai és a REPEAT némák maradtak. A következő indításkor a készülék közölte a megérkezést.

**A problémát a ChatGPT-vel közösen vizsgáltuk ki és oldottuk meg.**

A Laguna III-ban a módosított Special NQi hanggal az első próbán működött a hangos útmutatás és a célba érkezés felismerése. A tulajdonos a további használat után is sikeresnek értékelte a javítást. A változatot Renault Laguna III Grandtour és Mégane III Coupé modellekben teszteltük.

[VALÓSZÍNŰ] A vizsgált Carminat TomTom LIVE a nulla dekódolt hangmintát tartalmazó utasítások kezelésénél akadt el. A javítás a két érintett rekordot rövid, lejátszható csendre cseréli. A [tesztnapló](docs/tesztek.md) részletezi a méréseket és a következtetés korlátait.

## Az eredeti közösségi hang

A **Special Női** (a hangválasztóban **Special NQi**) magyar hangcsomagot a TomTom közösség egyik tagja készítette iGO-hangmintákból. A mentett `data72.tlv` a csomagot `community` besorolással és `Special_N_i` azonosítóval jelöli. A leírás szerint az átalakítás célja a természetesebb magyar szórend volt. Az **1.0** a javító verziószáma.

A hangot **Andrea** néven is említik. Az [Index TomTom-fórumán](https://forum.index.hu/Article/showArticle?na_order=6000&na_start=1500&na_step=500&t=9184285) 2009. szeptember 6-án ezen a néven azonosították az iGO-ból konvertált magyar hangot. A vizsgált Special NQi csomag használója megerősítette, hogy ugyanarról a hangról van szó. Az Andrea név önmagában nem azonosítja a javítóval kompatibilis fájlverziót.

**Hol található az eredeti?** A vizsgált példány korábban a TomTom HOME-on keresztül került a kártyára. A [TomTom hangkatalógusában](https://www.tomtom.com/en_eu/navigation/maps-services/navigation-voices/) nem találtunk ellenőrizhető letöltést ehhez a közösségi változathoz. A saját SD-kártyád vagy egy korábbi HOME-mentés `voices` mappájában keresd a három `data72` fájlt. Az eredeti CHK mérete 625 468 bájt. A javító a fájl tartalmát is ellenőrzi.

## Melyik navigációval használható?

A javító a hangfájlokat dolgozza fel, így más márkájú autó mentésével is használható, ha ugyanazt a támogatott hangcsomagot tartalmazza. **A ZIP sikeres elkészítése önmagában nem igazolja, hogy az adott készülék be tudja tölteni.**

| Márka | Gyári TomTom rendszer | Tapasztalat ezzel a javítással |
| --- | --- | --- |
| Renault | Carminat TomTom LIVE | Laguna III Grandtour – a hangutasítás és a célba érkezés felismerése működött. |
| Renault | Carminat TomTom LIVE | Mégane III Coupé – tesztelve. A részletes eredményeket még nem rögzítettük. |
| Renault | Carminat TomTom (LIVE nélküli) | Nincs autós teszt. |
| Mazda | NB1, NB1 LIVE | Nincs autós teszt. |
| Fiat | Blue&Me TomTom | Nincs autós teszt. |
| Lancia | Ypsilon – Blue&Me TomTom LIVE, gyári dokkolós kivitel | Nincs autós teszt. |

A [TomTom gyári rendszerekről szóló útmutatója](https://help.tomtom.com/hc/en-us/articles/7664939544466-Updating-the-map-of-your-in-dash-navigation-device) és a [Lancia Ypsilon rendszerének bemutatója](https://corporate.tomtom.com/static-files/f35e96a0-7e11-4255-9f5e-127117cf6628) a készülékek azonosításában segít. A felsorolt rendszerek eltérő frissítési módokat használhatnak. Az alábbi SD-kártyás visszamásolást csak akkor alkalmazd, ha a saját készülékeden is hozzáférsz a meglévő három fájlhoz a `voices` mappában. Más hangot ne nevezz át `data72`-re.

## Special NQi 1.0 – offline javító

[Special_NQi.html letöltése](https://github.com/sclgroup/laguna-iii-carminat-tomtom/raw/refs/heads/main/tools/Special_NQi.html) · [Forráskód](tools/Special_NQi.html)

1. Mentsd a HTML-fájlt a gépedre, majd nyisd meg helyben Edge-ben vagy Chrome-ban. Ha a GitHub a forrást mutatja, válaszd a **Download raw file** gombot.
2. A kártya mentéséből jelöld ki együtt a `data72.chk`, `data72.vif` és `data72.tlv` fájlokat. A program helyben dolgozik, a saját TLV változatlanul kerül a ZIP-be.
3. Készítsd el és mentsd a ZIP-et. Az eredeti három fájlt őrizd meg külön. A ZIP `voices` mappájából a három fájlt másold az SD-kártya meglévő `voices` mappájába. Visszaállításhoz a mentett három fájlt másold vissza.

A támogatott eredeti CHK SHA-256 értéke `d2c3ae47a9530633b687e4240b3718dde6ccc2e079e01f12df4cf15638a89c67`. A program a kész 1.0-s CHK-t is felismeri. A 29-es, 30-as és 58-as rekord 100 ms névleges csendet kap, így a „yards” szó is kimarad. Metrikus használatra készült. A VIF második sora a `data72.chk` fájlra mutat. A referenciamentéssel mindhárom kimeneti fájl bájtra egyezik az autóban kipróbált csomag megfelelő fájljával.

## Dokumentáció

| Dokumentum | Tartalom |
| --- | --- |
| [Autós próbák és CLIP](docs/diagnosztika.md) | Tünetek, ellenpróbák, vezérlők, hibakódok |
| [Special NQi és loopback](docs/sd-kartya.md) | A VIF egybájtos eltérése, hangminták, mentett beállítások |
| [Frissítés és tesztnapló](docs/tesztek.md) | QuickGPSfix, térkép, kontrollhang, ismételhető mérések |

## Vizsgált rendszer

2011-es Laguna III Grandtour Phase 2, M9R820, PK4, NAV1G2, Arkamys RAD13A. A készülék névjegyében az alkalmazás verziója `9.884.1609031.550`, az OS `1574740`, a GPS `1.20`, a Boot `83.9378`. A frissítés előtti térkép Europe `1160.12990`.

A részletes diagnosztikai adatok a Laguna III-ra vonatkoznak. A [FELTÉTELEZÉS] jelölés vizsgálandó magyarázatot jelent.

## Hasonló eset bejelentése

A [tesztnapló](docs/tesztek.md) adatait érdemes megadni. Különösen hasznos, ha a hangpróba és a REPEAT ugyanazon indítás alatt történt. A menüket álló, biztonságosan leparkolt autóban kezeld.

A javító csak a néma cseremintákat tartalmazza. Ne tölts fel VIN-t, készülékazonosítót, címet, nyers CLIP-képet, SD-mentést, térképet vagy hangcsomagot.
