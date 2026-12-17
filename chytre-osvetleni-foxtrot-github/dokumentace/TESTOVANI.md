# Testování projektu

Testování probíhalo v simulovaném prostředí PLC. Následující tabulka odděluje **již ověřené chování** od **doporučených závěrečných kontrol**. Nejde o protokol měření fyzického zařízení.

## Ověřené funkce

| Test | Postup / vstup | Očekávaný výsledek | Zjištění |
|---|---|---|---|
| Individuální ovládání | Kliknout na žárovku v půdorysu | Změní se stav příslušného okruhu | Funkční podle průběžného testování |
| Centrální ovládání | Zapnout vše, poté vypnout vše | Všech osm okruhů se přepne | Funkční podle průběžného testování |
| Individuální jas | Zadat například 65 % a použít předvolby | Hodnota se projeví na výsledném jasu | Funkční podle průběžného testování |
| Omezení jasu | Zkouška hodnot mimo rozsah při vývoji | Výsledek jasu je omezen na 0–100 % | Ověřeno při ladění L1 |
| Hranice nočního režimu | Interval 17:00–20:47, sledovat čas 20:46 a 20:47 | V 20:46 noční režim aktivní, v 20:47 neaktivní | Ověřeno v simulaci |
| Zámek jasu L1 | Nastavit 75 %, zamknout, zhasnout | Výsledný jas 0 %, uložená hodnota 75 % | Ověřeno screenshoty |
| Odemčení L1 | Odemknout zhasnuté světlo | Uložená hodnota se vrátí na 0 | Ověřeno screenshoty |
| Zámky všech okruhů | Vyzkoušet zámky na L1–L8 | Nastavení se při zamknutí uchová | Funkčnost všech osmi zámků potvrdil autor |

## Doporučené závěrečné testy před odevzdáním

Tyto testy jsou návrhem kontrolních scénářů; nejsou zde označeny jako nové, doložené výsledky.

| Test | Postup | Očekávaný výsledek |
|---|---|---|
| Interval přes půlnoc | Nastavit 22:00–06:00, vyzkoušet před 22:00 a po půlnoci | Noční režim aktivní mezi 22:00 a 06:00 |
| Stejný začátek a konec | Nastavit obě hodnoty například na 22:00 | Noční režim neaktivní |
| Předvolby + Výchozí | Při rozsvíceném L1 zvolit 25 %, 75 %, Výchozí | Po Výchozí se použije automatický jas |
| Zámek + centrální vypnutí | Zamknout L1 na 75 %, vypnout všechna světla, znovu rozsvítit | L1 obnoví 75 % |
| Odemčení při zhasnutém světle | Odemknout světlo se zapamatovaným jasem | Individuální hodnota se vynuluje |
| Přepnutí režimu se zamknutím | Zamknout 75 %, změnit denní/noční režim | Individuální jas zůstane 75 % |
| Ovládání všech osmi místností | V každé místnosti samostatně zapnout, nastavit a vypnout | Každá místnost reaguje nezávisle |

## Poznámka k zobrazení 0 % v editoru

Na některých vývojových screenshotech je u výchozího nočního jasu uvedeno 0 %. Podle autora šlo o stav při **HALT** (PLC nebylo spuštěné), nikoli o běžnou nastavenou hodnotu při běhu programu. Pro závěrečnou dokumentaci je vhodnější doplnit screenshot ze spuštěné simulace.
