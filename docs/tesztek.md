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

A korábban mentett Special NQi 59 bejegyzése közül a nullától számozott 29. és 30. dekódolásakor nem keletkezett PCM-minta. Marika azonos indexű két bejegyzésében van hangadat. A pozíciók nyelvtani funkciója ismeretlen.

[FELTÉTELEZÉS] A nulla hosszúságú bejegyzés kezelése közrejátszhat az időszakos elnémulásban. Egy külön próbapéldányban csak a két üres bejegyzést váltottuk rövid néma szakaszokra. A többi 57 bejegyzés bájtra egyezik az eredetivel. Mind az 59 bejegyzés dekódolható számítógépen. A módosított csomag autós próbája még hátravan.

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
