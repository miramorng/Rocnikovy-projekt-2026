# Testování projektu

Testování probíhalo v simulovaném prostředí PLC. Následující tabulka odděluje **již ověřené chování** od **doporučených závěrečných kontrol**.

## Ověřené funkce

| Test | Postup / vstup | Očekávaný výsledek | Zjištění |
|---|---|---|---|
| Individuální ovládání | Kliknout na žárovku v půdorysu | Změní se stav příslušného okruhu | Funkční podle průběžného testování |
| Centrální ovládání | Zapnout vše, poté vypnout vše | Všech osm okruhů se přepne | Funkční podle průběžného testování |
| Individuální jas | Zadat například 65 % nebo použít předvolby | Hodnota se projeví na výsledném jasu | Funkční podle průběžného testování |
| Omezení jasu | Zkouška hodnot mimo rozsah při vývoji | Výsledek jasu je omezen na 0–100 % | Ověřeno při ladění L1 |
| Hranice nočního režimu | Interval 17:00–20:47, sledovat čas 20:46 a 20:47 | V 20:46 noční režim aktivní, v 20:47 neaktivní | Ověřeno v simulaci |
| Zámek jasu L1 | Nastavit 75 %, zamknout, zhasnout | Výsledný jas 0 %, uložená hodnota 75 % | Funkční podle testování |
| Odemčení L1 | Odemknout zhasnuté světlo | Uložená hodnota se vrátí na 0 | Ověřeno testováním |
| Zámky všech okruhů | Vyzkoušet zámky na L1–L8 | Nastavení se při zamknutí uchová | Ověřena funkčnost všech osmi zámků |
| Interval přes půlnoc | Nastavit 22:00–06:00, vyzkoušet před 22:00 a po půlnoci | Noční režim aktivní mezi 22:00 a 06:00 | Funkční podle testování |
| Stejný začátek a konec | Nastavit obě hodnoty například na 22:00 | Noční režim neaktivní | Funkční podle testování |
| Předvolby + Výchozí | Při rozsvíceném L1 zvolit 25 %, 75 %, Výchozí | Po Výchozí se použije automatický jas | Funkční podle testování |
| Zámek + centrální vypnutí | Zamknout L1 na 75 %, vypnout všechna světla, znovu rozsvítit | L1 obnoví 75 % | Funkční podle testování |
| Odemčení při zhasnutém světle | Odemknout světlo se zapamatovaným jasem | Individuální hodnota se vynuluje | Funkční podle testování |
| Přepnutí režimu se zamknutím | Zamknout 75 %, změnit denní/noční režim | Individuální jas zůstane 75 % | Funkční podle testování |
| Ovládání všech osmi místností | V každé místnosti samostatně zapnout, nastavit a vypnout | Každá místnost reaguje nezávisle | Funkční podle testování |

---
