# Special NQi és a mentett navigációs állapot

[Áttekintés](../README.md) · [Próbaterv](tesztek.md)

## A fájlnév eltérése

A vizsgált SD-mentésben a `voices/data72.vif` második sora `data73.chk`, miközben a csomagban csak `data72.chk` található ehhez a hanghoz (625 468 bájt). A TLV a 72-es fájlpárra hivatkozik. A VIF első sora `Special_N_i`, a harmadik `Special NQi`. A megjelenített névben lévő szóköz szerepét semmi nem igazolta.

A próbapéldányban csak a második sorban változott egy ASCII-bájt, a 3-as helyére 2-es került. Mindkét fájl 57 bájtos, CRLF sorvégekkel. Az ellenőrzőösszegek kizárólag erre a két példányra érvényesek.

| VIF | SHA-256 |
| --- | --- |
| Eredeti | `86c206446d85ffec488608a8af192a19c42c890d35dcb28fca5b8f60dd81c003` |
| Próbapéldány | `3656fe2f4560c9cfc1ec1f630a52d2796ab2a5943465ea56441f4e89e1b3aff6` |

A két összehasonlított mentésben a CHK egyezett. A 59 beágyazott Ogg-bejegyzés közül a nullától számozott 29. és 30. dekódolásakor nem keletkezett hangminta. Lehetnek szándékosan üresek. A hanganyagot változatlanul hagytuk.

[FELTÉTELEZÉS] A hibás hivatkozás befolyásolhatja a hang betöltését. Nem igazolt, hogy az alkalmazás ezt a sort használja a hibás menetben. A javított példány hatása autóban még ellenőrizendő. Kontrollként Marika (`data51`) vagy Ervin (`data173`) használható, mindkettőnél egyezik a hivatkozás a fájlnévvel.

## Mit mutatott a loopback?

A `loopdir/loopback.ex3` egy 15 MiB-os ext3 lemezkép. Az `Europe/MapSettings.cfg` személyes beállításokat és kedvenceket tartalmazhat. A `ttgo.bif` készülékadatokat is tárol. Ezeket a fájlokat kezeld privát adatként.

- A vizsgált példányban `CurrentVoiceInfo=Thomas` szerepelt a Special NQi ismételt kiválasztása után is. Ez egy mentett mező, az aktív hangot ebből nem lehet biztosan azonosítani.
- Az `itn/temporary.iti` kizárólag UTF-8 BOM-ot tartalmazott. Ebben a példányban nem volt olvasható útiterv.
- A kártyát az autó elalvása után, menübeli leválasztás nélkül vették ki. A fájlrendszeren a `needs_recovery` jelző aktív volt. Ebből önmagában nem következik adatvesztés.
- Külön másolaton a napló visszajátszása után a MapSettings.cfg mérete 5448-ról 5886 bájtra változott. A Thomas mező megmaradt.

A mentett lemezképet a hangpróba idejére hagyjuk érintetlenül. A régi kép visszaírása felülírhat újabb kedvenceket és beállításokat.
