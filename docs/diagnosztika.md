# Autós próbák és CLIP

[Áttekintés](../README.md) · [Próbaterv](tesztek.md)

## Mikor jön elő?

| Helyzet | Megfigyelés |
| --- | --- |
| Indítás aktív útvonallal | A hangos útmutatás több alkalommal működött. |
| Cél megadása indítás után | A térkép működött, az útmutatás többször néma maradt. |
| Célcsere működő hang mellett | Öt próbából háromszor megmaradt, kétszer eltűnt a hang. Egyszer csak 10–20 km után némult el. |
| Hiba közben | A pozíciókövetés és a képernyős útmutatás tovább működött. A REPEAT néma volt. A rádió lejátszását az utasítás nem szakította meg. |
| Megérkezés | A navigáció aktív maradt. A következő indításkor elhangzott a megérkezés. |
| Óra és pozíció | Kézi útvonaltörlés környékén, máskor a következő indításkor jelent meg a `--:--`. Perceken belül visszatért az idő. Néma útmutatás és elmaradt megérkezés pontos óra mellett is előfordult. |

Az öt célcsere kis minta. A hiba kezdetét nem sikerült egy konkrét frissítéshez kötni.

## Hangpróba és tényleges útmutatás

Korábban a figyelmeztetések is elnémultak. Egy későbbi, hosszú és kétszeri rendszerindítást követő próbán a hangminta és a figyelmeztető hang is működött, az útvonal hangja és a megérkezés feldolgozása mégis kimaradt. A menüben a „Hang letiltása” művelet látszott.

Működő hangpróbánál a rádió megszakadt az „Interruption navigation” felirat nélkül is. Ezért a feliratot, a rádió megszakítását és a hallható beszédet külön kell feljegyezni.

A forrásváltás (FM, Bluetooth, CD), telefonhívás és rövid ki- és bekapcsolás nem hozott tartós javulást. A teljes leállás után időnként visszatért a hang. Gyári visszaállítás, újratelepítés és másik SD-kártya mellett is előfordult a hiba.

## CLIP 214.0.3 · CAN-M

| Cím | Egység | Cikkszám | Program / VDIAG | Kiolvasás |
| --- | --- | --- | --- | --- |
| 261 | R208 rádió | 283C28173R | 8811 / 64 | Nincs jelen lévő vagy tárolt hiba |
| 662 | Kommunikációs egység | 259201014R | 65FF / 49 | Tárolt DTC933D11, jobb oldali segédkör, CC.0 |
| 1714 | Multimédia-interfész | 280380655R | 8700 / 14 | A hálózati áttekintésben zöld |
| 1917 | Erősítő | 280630003R | 0034 / 04 | Tárolt DTC931113, bal hátsó hangszóró, CO |

A kiolvasott élő adatokban nem találtunk közvetlen jelzést a navigáció hangkapcsolási igényéről. A tárolt hibák kapcsolata a némulással nincs igazolva. Azt sem sikerült eldönteni, hogy ezen a változaton milyen jel kéri a rádió megszakítását. A Laguna III Grandtour és a Mégane III Coupé navigációja egyaránt Carminat TomTom LIVE. A rádiók eltérnek, így a hangátvitel összehasonlítása korlátozott. A Lagunában RAD13A, a Mégane-ban RAD05 rádió van.

[FELTÉTELEZÉS] Az útvonalhoz tartozó események feldolgozása akadhat el. Ezt a működő hangpróba mellett elmaradó megérkezés indokolja. A megfigyelés önmagában nem zárja ki a rádió és a navigáció közötti kommunikáció hibáját. A jelenlegi adatok alapján rádió-újraprogramozást nem javaslunk.
