# Řazení programů

Aplikace pro Android, která seřadí seznam programů vyexportovaný z televize na USB disk.

**[Stáhnout aplikaci (APK)](https://github.com/yardapb/razeni-programu/raw/main/aktualizace/Razeni_programu_1.8.apk)** – Android 7 nebo novější

1. APK stáhněte do telefonu a při instalaci povolte instalaci z neznámého zdroje.
2. V televizi vyexportujte seznam programů na USB disk a připojte ho k telefonu přes OTG.
3. Aplikace na disku najde nejnovější seznam. Otevřete ho, seřaďte a uložte zpět na USB. Pak ho v televizi importujte.

Umí seznamy z těchto televizí:

- Samsung a Sencor s Tizenem (`Channel_list….zip`), vyzkoušeno na Sencoru
- Sony s Android TV (`sdb.xml`), vyzkoušeno na televizi
- LG s webOS (`GlobalClone….TLL`)
- starší Samsung, zhruba 2009 až 2015 (`….scm`)
- starší LG (`xx….TLL`), programy z kabelu a antény
- Philips (složka `ChannelMap_30`, `45`, `100` až `115` nebo `Repair`, případně `CM_…_LA_CK.xml`)
- Panasonic Viera (`svl.db`, `svl.bin`)
- Hisense a část televizí Loewe (`channel….db`, `servicelist….db`)
- Grundig (`dvbc_config.xml`)

U značek bez poznámky je zápis ověřený jen na ukázkových souborech. Úpravy seznamů jsou na vlastní riziko, původní soubor si aplikace sama zálohuje.

Další verze nabídne aplikace sama. Bere je ze složky `aktualizace`.
