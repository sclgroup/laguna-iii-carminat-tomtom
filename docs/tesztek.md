# Frissítés és tesztnapló

[Áttekintés](../README.md) · [SD-vizsgálat](sd-kartya.md)

## 2026. december 22. – Frissítés előtti állapot

| Tétel | Érték |
| --- | --- |
| Europe | 1160.12990 |
| ephem/packedephemeris.ee | 62 946 bájt |
| ephem/ee_meta.txt | 17 bájt, `Expiry=1771835477` |
| ephem/ee_meta.tlv | 635 bájt |
| HOME ajánlata | QuickGPSfix, 60 KB, `1798403787`, letöltésre vár |

Az Expiry Unix-időként 2026. február 23. 09:31:17 magyar idő szerint. [FELTÉTELEZÉS] Ha a HOME verziószáma is lejárati idő, az új érték 2026. december 27. 21:36:27. Ezt a frissítés után az ee_meta.txt alapján ellenőrizzük. A kártyán lévő régi dátumból nem állapítható meg, hogy a LIVE kapcsolat útján milyen adatokat kapott a készülék.

## 2026. december 24. – A hanghiba újra jelentkezett

Az újonnan létrehozott loopback mellett az útmutatás először működött. Több azonos településen belüli célváltás után egy másik városban lévő cél kiválasztásakor elnémult. A kártyát aktív útvonal mellett, a menüből választották le.

| Ellenőrzés | Eredmény |
| --- | --- |
| Térkép | Europe 1180.13380 az Europe.pna és a ttgo.bif szerint is |
| Hang | A mentett hang Special NQi. A data72.vif bájtra egyezik a javított példánnyal. A CHK nem szerepelt ebben a mentésben. |
| ext3 | Tiszta állapot, az e2fsck -fn kilépési kódja 0 |
| Europe/mapsettings.cfg | 5068 bájt. A megadott cél címe három helyen azonos formában olvasható. |
| itn/temporary.iti | Csak a három bájtos UTF-8 BOM szerepel benne aktív navigáció mellett is. |

A VIF-javítás és az új lemezkép együtt sem akadályozta meg a hibát. A naplóban több mentett állapot található, de nincs adat arról, melyiknél némult el a navigáció. A városváltás szerepe nyitott kérdés.

**Következő kontroll** – Azonos célokkal és beviteli móddal ismételjük meg a próbát Marikával, majd Special NQi-val, külön teljes leállás után. Változtassuk a településváltás sorrendjét is. A hangminta és a REPEAT eredményét ugyanabban a hibás állapotban rögzítsük.

**Külön kameramegfigyelés** – A loopback Europe könyvtárában három nulla bájtos `.wh.Safety_Cam_HU_TomTom*` bejegyzés van. A Premium változathoz ilyen jelölést nem találtunk. Ebből a fizikai törlés, az előfizetés állapota és a hanghibával való kapcsolat nem állapítható meg.

## 2026. december 25. – Marika kontrollpróba

Marikával a kipróbált menetben az útmutatás, minden figyelmeztető hang és a célba érkezés felismerése működött. A vezető a gyári magyar bemondásokat nyelvtanilag nehezen érthetőnek találta. Az ismétlések száma és a két próba útvonalának egyezése nincs dokumentálva.

A korábban mentett Special NQi 59 bejegyzése közül a nullától számozott 29. és 30. dekódolásakor nem keletkezett PCM-minta. Marika azonos indexű két bejegyzésében van hangadat. A gyári hangminták meghallgatása alapján a felhasználó megerősítette a két index jelentését. A 29-es a „fizetőkapu”, a 30-as az „indulás” bemondásnak felel meg.

[FELTÉTELEZÉS] A nulla hosszúságú bejegyzés kezelése közrejátszhat az időszakos elnémulásban. Egy külön próbapéldányban csak a két üres bejegyzést váltottuk rövid néma szakaszokra. A többi 57 bejegyzés bájtra egyezik az eredetivel. Mind az 59 bejegyzés dekódolható számítógépen. A kétrekordos változathoz még nincs külön autós teszteredmény.

## 2026. december 25. – Öt hang összevetése és a három néma rekord próbája

A táblázat az eredeti CHK-fájlokra vonatkozik. A rekordindexek nullától indulnak. Az üres rekordból az FFmpeg nulla PCM-mintát adott ki. A közel néma kategóriába a legalább egy mintát tartalmazó, 512 alatti abszolút csúcsú felvételeket soroltuk 16 bites előjeles PCM-re dekódolás után. Ez saját mérési küszöb.

| Hang | Fájl | Rekordok száma | Üres indexek | Közel néma indexek | 01 04 fejlécű indexek |
| --- | --- | ---: | --- | --- | --- |
| Special NQi | data72.chk | 59 | 29, 30 | – | – |
| Marika | data51.chk | 59 | – | 0, 11, 58 | 0, 11, 58 |
| Ervin | data173.chk | 62 | – | 0, 59, 60, 61 | 0, 54, 59, 60, 61 |
| Tim (UK) | data04.chk | 59 | – | – | – |
| Jane (UK) | data05.chk | 59 | – | – | 54 |

Ervin 59–61. rekordja bájtra egyezik a saját 0. rekordjával. Ervin és Jane 54. rekordja extra tömörítésű és hallható. A rekordszám eltérése önmagában nem bizonyít hibát.

### Special NQi – 29, 30 és 58

[FELTÉTELEZÉS] Úticélváltáskor a navigáció megpróbálhatja lejátszani a 30-as („indulás”) rekordot. A meghallgatás alapján a bemondás azonosítható. Azt még nem igazoltuk, hogy a készülék az elnémuláskor ezt a rekordot hívja meg, vagy hogy az üres hangminta okozza a hibát.

A korábbi kétrekordos próba mellett elkészült egy második változat. A 29-es és 30-as üres rekord mellett az 58-as „yards” bemondást is csendre cseréltük a magyar, metrikus használathoz. Angolszász mértékegységekkel így kimaradhat a mértékegység bemondása.

- `voices/data72.chk` – 59 rekord, 621 348 bájt. A többi 56 rekord az eredetivel bájtra egyezik. Mindhárom cserélt Ogg névleges hossza 100 ms (2205 / 22 050 Hz). Az FFmpeg csővezetéken dekódolva rekordonként 1949 PCM-mintát adott ki, mindegyik értéke nulla.
- `voices/data72.vif` – a második sorban a javított `data72.chk` hivatkozás szerepel.
- `voices/data72.tlv` – a december 24-i mentés változatlan metaadatai. Az azonosítókat tartalmazó fájl és a hanganyag nem része a nyilvános repónak.

A háromrekordos CHK SHA-256 értéke `1a9b25997de265e761aa97d70873423c05a5dcff07dccf2fd80ef8db87fb9cbe`.

**Renault Laguna III Grandtour – első próba a háromrekordos változattal.** A vezető beszámolója szerint a hangutasítások működtek, és a navigáció a célba érkezést is rendben felismerte még az adott út végén. Korábban a hibás állapotban ez csak a következő indításkor történt meg. Az első próba után az időszakos hiba miatt folytatódott a tesztelés. A három egyidejű módosításból nem derül ki, melyik befolyásolta az eredményt.

**Renault Mégane III Coupé.** A Lagunához hasonlóan ebben az autóban is Carminat TomTom LIVE működik. A tulajdonos megerősítette, hogy a háromrekordos Special NQi 1.0 változatot ebben az autóban is kipróbálták. A hangutasításokról és a célba érkezés felismeréséről ehhez az autóhoz még nincs külön mérési adat.

**A próba megismétlése.** Mentsük el a három korábbi fájlt az SD-kártyán kívül, majd csak ezt a három fájlt másoljuk a kártya meglévő `voices` mappájába. A térkép és a loopback maradjon változatlan. Teljes leállás után ellenőrizzük a hangválasztást, majd álló helyzetben ismételjük meg a településváltásokat. Rögzítsük az automatikus utasítások, a REPEAT, a riasztások és a célba érkezés eredményét. A kétrekordos változattal azonos körülmények között összevetve külön vizsgálható az 58-as csere hatása.

## 2026. december 27. – Sikeres javítás

A hibát a ChatGPT-vel közösen vizsgáltuk ki és oldottuk meg. Én végeztem az autós próbákat és a CLIP-méréseket. A ChatGPT segítségével összehasonlítottuk az öt hangcsomagot, azonosítottuk a két üres hangmintát, majd elkészítettük az offline javítóeszközt.

A tulajdonos a további használat alapján sikeresnek értékelte a Special NQi 1.0 javítást. A Lagunában a hangos útmutatás és a célba érkezés felismerése ismét működik.

[VALÓSZÍNŰ] A vizsgált Carminat TomTom LIVE hibásan kezelte azokat a hangutasításokat, amelyekből dekódoláskor nulla PCM-minta keletkezett. Az öt vizsgált hangcsomag közül csak az eredeti Special NQi tartalmazott ilyen rekordokat (29 és 30). A javított változatban a csendnek mérhető időtartama van.

A csere egyszerre három rekordot érintett. A 30-as („indulás”) önálló szerepét és a lejátszás elakadásának belső mechanizmusát nem igazoltuk. Az 58-as („yards”) eredetileg hallható volt, ezt nyelvi okból némítottuk.

## December 22-i eredeti mérési terv

1. **Mentés.** A TomTom menüjéből válaszd le az SD-kártyát. Frissítés előtt készíts teljes mentést a repón kívül, és ellenőrizd, hogy a loopback és a voices mappa is olvasható.
2. **QuickGPSfix.** Ha a HOME engedi, csak ezt az egy tételt telepítsd. Az ephem mappát előtte hagyd változatlanul. Hiba esetén jegyezd fel a pontos üzenetet és az érintett fájl nevét. A korábbi átnevezés szükségessége még nem igazolt.
3. **Ellenőrzés.** Hasonlítsd össze a fájlokat az alábbi parancsokkal. A HOME eszközleválasztása után azonos körülmények között mérd meg a pozíció és az óra visszatérését.
4. **Térkép.** Külön menetben frissítsd. Jegyezd fel a verziót, majd ugyanazzal a hanggal ismételd meg a próbát.
5. **Hang.** Azonos térképpel, külön teljes leállások után próbáld ki az eredeti Special NQi-t, Marikát és az egybájtos VIF-próbapéldányt. Mindegyikkel tesztelj indításkor meglévő és csak később megadott útvonalat. A hangot még a leállítás előtt válaszd ki. A következő indításkor ellenőrizd a kiválasztást. Minden esetet többször ismételj meg.

### Csak olvasó PowerShell-ellenőrzés

A meghajtóbetűjelet ellenőrizd. Futtasd a frissítés előtt és után, amikor a HOME éppen nem ír a kártyára.

```powershell
$sd = 'F:\'
Get-ChildItem (Join-Path $sd 'ephem') -File |
    Select-Object Name, Length, LastWriteTime
Get-Content (Join-Path $sd 'ephem\ee_meta.txt')
foreach ($rel in 'voices\data72.vif','ephem\packedephemeris.ee','loopdir\loopback.ex3') {
    $file = Join-Path $sd $rel
    if (Test-Path -LiteralPath $file -PathType Leaf) {
        Get-FileHash -LiteralPath $file -Algorithm SHA256
    } else {
        Write-Warning "Hiányzik $rel"
    }
}
```

A loopback változása normál használatkor is lehetséges. Az eltérő hash csak a tartalom változását mutatja.

### Másolható mérési lap

| Mező | Eredmény |
| --- | --- |
| Próba sorszáma, térkép, hang, VIF-változat | |
| Teljes leállás után indult? Volt aktív útvonal? | |
| Óra és pontos pozíció megjelenése másodpercben | |
| Hangminta / figyelmeztetés / REPEAT | |
| Automatikus utasítás / rádió megszakadása / felirat | |
| Célcsere után és 20 km elteltével | |
| Célba érkezés feldolgozása / következő indítás | |

A kimaradt mérést „nem tesztelt” jelöléssel rögzítsd. Egyetlen sikeres út az időszakos hiba miatt nem igazolja a javítást.

## Gyártói háttéranyagok

- [TomTom HOME – Carminat frissítése](https://help.tomtom.com/hc/en-us/articles/360013960979-Updating-your-Carminat-TomTom-Carminat-TomTom-LIVE)
- [TomTom – QuickGPSfix](https://help.tomtom.com/hc/en-ie/articles/360013960459-About-QuickGPSfix)
- [Renault – Carminat TomTom magyar kezelési útmutató (PDF)](https://world.e-guides.renault.com/sites/default/files/statics_pdfs/MUL/Carminat-Tom-Tom-NX947_HUN.pdf)
