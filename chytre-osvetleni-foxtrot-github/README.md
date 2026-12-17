# Inteligentní osvětlení rodinného domu – PLC Foxtrot

**Ročníkový projekt | školní rok 2026/2027**

Projekt představuje řízení osvětlení modelového rodinného domu pomocí PLC **Foxtrot**. Řídicí program byl vytvořen v **Mosaic 2026.1** grafickým jazykem **CFC**. Pro ovládání a zobrazení stavů slouží webová vizualizace vytvořená ve **WebMakeru**.

> **Stav projektu:** Funkce byly vytvořeny a ověřovány v simulaci PLC. Nejde o doloženou fyzickou instalaci ani měření skutečné elektrické spotřeby.

## Ukázka vizualizace

**Půdorys domu – hlavní ovládací stránka**

![Půdorys domu ve WebMakeru](obrazky/vizualizace-pudorys.png)

**Nastavení osvětlení – jas a zámky**

![Osm panelů nastavení jasu ve WebMakeru](obrazky/nastaveni-osvetleni.png)

## Funkce systému

- Samostatné zapnutí a vypnutí osmi světelných okruhů kliknutím na žárovku v půdorysu.
- Centrální ovládání všech světel: pokud některé nesvítí, tlačítko rozsvítí všechna; pokud všechna svítí, zhasne všechna.
- Automatický denní/noční režim podle času PLC a uživatelsky zadaného intervalu (včetně intervalu přes půlnoc).
- Výchozí denní jas **100 %** a nastavitelný společný výchozí noční jas.
- Individuální jas jednotlivých světel: rychlé volby **25 / 50 / 75 / 100 %**, přesná číselná hodnota a volba **Výchozí**.
- Uzamčení individuálního jasu pro každý okruh: při zamknutí se nastavení zachová i po zhasnutí.
- Dvě vzájemně propojené stránky WebMakeru: **Vizualizace** a **Nastavení osvětlení**.

## Světelné okruhy

| Okruh | Místnost |
|:--:|---|
| L1 | Obývací pokoj |
| L2 | Kuchyň |
| L3 | Ložnice |
| L4 | Koupelna |
| L5 | Chodba 2 |
| L6 | Chodba 1 |
| L7 | Jídelna |
| L8 | WC |

## Základní princip

Uživatelský povel z WebMakeru (`WEB_Lx`) je v CFC zpracován detektorem náběžné hrany `R_TRIG`. Logika `XOR` překlápí stav příslušného světla (`SVETLO_Lx`). Aktuální jas (`JAS_Lx`) závisí na stavu světla, denním/nočním režimu a případném vlastním nastavení (`JAS_DOCASNY_Lx`). Funkce zámku (`ZAMEK_JAS_Lx`) rozhoduje, zda se vlastní nastavení po vypnutí světla uchová.

**Pozor:** Hodnota `JAS_DOCASNY_Lx = 0` znamená návrat k automatickému výchozímu jasu, **nikoli povel ke zhasnutí**. Samotné zhasnutí řeší stav `SVETLO_Lx`.

## Dokumentace

- [Technický elaborát](dokumentace/ELABORAT.md) – návrh, použité nástroje, principy programu a vizualizace.
- [Testování](dokumentace/TESTOVANI.md) – scénáře testování a doložené výsledky.
- [Projekt Mosaic](mosaic/README.md) – pokyny k doplnění originálního projektu.

## Struktura repozitáře

```text
chytre-osvetleni-foxtrot/
├── README.md
├── dokumentace/
│   ├── ELABORAT.md
│   └── TESTOVANI.md
├── obrazky/
│   ├── vizualizace-pudorys.png
│   ├── nastaveni-osvetleni.png
│   └── cfc-zamek-l1.png
└── mosaic/
    └── README.md
```

## Spuštění a použití

1. Otevřete původní projekt v aplikaci **Mosaic 2026.1** (po doplnění originálních souborů do složky `mosaic/`).
2. Spusťte simulaci PLC a program.
3. V prostředí WebMaker otevřete stránku **Vizualizace**, případně stránku **Nastavení osvětlení**.
4. Zkoušejte změny stavů světel, časového režimu, jasu a uzamčení nastavené hodnoty.

> Tento repozitář zatím obsahuje dokumentaci a screenshoty. **Originální program Mosaic je potřeba do `mosaic/` ještě doplnit z počítače autora.** Nahrané obrázky nejsou náhradou za zdrojový projekt.

## Autor

**[Doplňte jméno a příjmení]**  
**[Doplňte školu a obor]**  
Školní rok 2026/2027
