# Renault Laguna III · Carminat TomTom LIVE

**Special NQi 1.0 · Első sikeres autós próba** · 2026. december 25.

A térkép követi az autót, de időnként elmarad a hangos útmutatás és a célba érkezés felismerése. Az egyik hibás menetben a hangminta megszólalt, miközben az útvonal utasításai és a REPEAT némák maradtak. A következő indításkor a készülék közölte a megérkezést.

A módosított Special NQi hanggal az első próbán működött a hangos útmutatás és a célba érkezés felismerése. A tartós eredmény és a pontos kiváltó ok még vizsgálat alatt áll.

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

A leírás egyetlen konfigurációra vonatkozik. A [FELTÉTELEZÉS] jelölés vizsgálandó magyarázatot jelent. A kiváltó ok és a tartós javítás még ismeretlen.

## Hasonló eset bejelentése

A [tesztnapló](docs/tesztek.md) adatait érdemes megadni. Különösen hasznos, ha a hangpróba és a REPEAT ugyanazon indítás alatt történt. A menüket álló, biztonságosan leparkolt autóban kezeld.

A javító csak a néma cseremintákat tartalmazza. Ne tölts fel VIN-t, készülékazonosítót, címet, nyers CLIP-képet, SD-mentést, térképet vagy hangcsomagot.
