
# Technický elaborát

## Návrh a realizace inteligentního osvětlení rodinného domu pomocí PLC Foxtrot

**Ročníková práce**  
Autor: **Miroslav Šeps**  
Školní rok: **2026/2027**  
Vývojové prostředí: **Mosaic 2026.1**  
Programovací jazyk: **CFC**  
Vizualizace: **WebMaker**

---

## 1. Úvod

V současné době se stále častěji využívají inteligentní systémy pro řízení domácností. Umožňují pohodlnější ovládání elektrických zařízení a přizpůsobení jejich provozu požadavkům uživatele. Jednou z oblastí automatizace budov je řízení osvětlení.

Pro svou ročníkovou práci jsem si zvolil návrh inteligentního osvětlení modelového rodinného domu. Cílem bylo vytvořit systém, který umí samostatně ovládat jednotlivá světla, regulovat jejich jas a automaticky přepínat denní a noční režim.

Řízení bylo realizováno v programu pro PLC Foxtrot vytvořeném ve vývojovém prostředí Mosaic 2026.1 s použitím grafického programovacího jazyka CFC. Pro uživatelské ovládání jsem vytvořil webové rozhraní pomocí nástroje WebMaker. Funkčnost byla ověřována v simulaci PLC.

## 2. Cíl práce

Hlavním cílem bylo naprogramovat a ve webové vizualizaci zpřístupnit inteligentní osvětlení modelového domu s osmi nezávislými světelnými okruhy. Požadoval jsem následující funkce:

1. Individuální zapnutí a vypnutí každého okruhu.
2. Centrální zapnutí a vypnutí všech osmi okruhů.
3. Individuální regulaci intenzity jasu pomocí předvoleb a číselného vstupu.
4. Automatický denní a noční režim podle aktuálního času PLC.
5. Nastavitelný začátek a konec nočního režimu, včetně intervalu přes půlnoc.
6. Společný výchozí noční jas.
7. Uzamčení nastavené individuální intenzity i při vypnutí světla.
8. Přehlednou webovou vizualizaci s půdorysem a samostatnou stránkou nastavení.

## 3. Použité prostředky

### 3.1 PLC Foxtrot

PLC Foxtrot představuje řídicí systém používaný při automatizaci budov. V projektu program zpracovává uživatelské povely, vyhodnocuje aktuální čas a stanovuje stav a požadovanou intenzitu jednotlivých světelných okruhů. Funkce jsem ověřoval na simulovaném PLC. Proto tato práce neprokazuje funkčnost fyzického výkonového zapojení svítidel.

### 3.2 Mosaic 2026.1 a jazyk CFC

Mosaic sloužil k vytvoření řídicího programu. Použil jsem grafický jazyk CFC, který umožňuje propojit funkční bloky do přehledného schématu. V programu se používají například bloky `R_TRIG`, `XOR`, `AND`, `OR`, `NOT`, `SEL`, `GT`, `GE`, `LT`, `NE` a `LIMIT`.

### 3.3 WebMaker

WebMaker jsem využil pro zobrazení aktuálního stavu světel a zadávání uživatelských povelů. Webové rozhraní obsahuje dvě propojené stránky: hlavní **Vizualizaci** s půdorysem domu a stránku **Nastavení osvětlení**.

## 4. Rozdělení světelných okruhů

| Okruh | Prostor | Stav světla | Výsledný jas | Individuální nastavení | Zámek jasu |
|---|---|---|---|---|---|
| L1 | Obývací pokoj | `SVETLO_L1` | `JAS_L1` | `JAS_DOCASNY_L1` | `ZAMEK_JAS_L1` |
| L2 | Kuchyň | `SVETLO_L2` | `JAS_L2` | `JAS_DOCASNY_L2` | `ZAMEK_JAS_L2` |
| L3 | Ložnice | `SVETLO_L3` | `JAS_L3` | `JAS_DOCASNY_L3` | `ZAMEK_JAS_L3` |
| L4 | Koupelna | `SVETLO_L4` | `JAS_L4` | `JAS_DOCASNY_L4` | `ZAMEK_JAS_L4` |
| L5 | Chodba 1 | `SVETLO_L5` | `JAS_L5` | `JAS_DOCASNY_L5` | `ZAMEK_JAS_L5` |
| L6 | Chodba 2 | `SVETLO_L6` | `JAS_L6` | `JAS_DOCASNY_L6` | `ZAMEK_JAS_L6` |
| L7 | WC | `SVETLO_L7` | `JAS_L7` | `JAS_DOCASNY_L7` | `ZAMEK_JAS_L7` |
| L8 | Jídelna | `SVETLO_L8` | `JAS_L8` | `JAS_DOCASNY_L8` | `ZAMEK_JAS_L8` |

Ve WebMakeru se proměnné typicky uvádějí s prefixem `Main.`, například `Main.JAS_DOCASNY_L1`.

## 5. Princip činnosti programu

### 5.1 Individuální ovládání

Kliknutím na žárovku v půdorysu vznikne impulsní povel `WEB_Lx`. Blok `R_TRIG` rozpozná náběžnou hranu. Výstupní impuls je následně použit pro přepnutí stavu světla prostřednictvím `XOR`, například `SVETLO_L1`. Ovládací proměnná se po vyhodnocení znovu nastaví na `FALSE`, aby bylo možné provést další kliknutí.

Díky této logice není nutné držet tlačítko stisknuté. Jedno kliknutí světlo zapne a další jej vypne.

### 5.2 Centrální ovládání všech světel

Pro hromadné ovládání slouží webový povel `WEB_VSE`. Program vyhodnocuje pomocí logického součinu `AND`, zda jsou zapnuté všechny světelné okruhy, a výsledek uchovává v proměnné `VSE_SVITI`.

- Jestliže **alespoň jedno světlo nesvítí**, centrální příkaz nastaví všechna světla do zapnutého stavu.
- Jestliže **svítí všech osm světel**, centrální příkaz je všechna vypne.

Ve vizualizaci je barva a nápis tlačítka navázaný na `VSE_SVITI`: zelená nabízí akci **Zapnout vše**, červená nabízí **Vypnout vše**.

### 5.3 Denní a noční režim

Aktuální čas PLC je poskytován do proměnné `CAS_AKT`. Uživatel nastavuje začátek (`NOC_OD`) a konec (`NOC_DO`) nočního intervalu.

Program rozlišuje dva případy:

**Interval přes půlnoc**, například 22:00–06:00:

```text
Noční režim = (aktuální čas >= 22:00) OR (aktuální čas < 06:00)
```

**Interval v rámci jednoho dne**, například 17:00–20:00:

```text
Noční režim = (aktuální čas >= 17:00) AND (aktuální čas < 20:00)
```

Pomocí porovnávacích bloků a přepínače `SEL` program zvolí správnou podmínku. Při shodném začátku a konci je noční režim neaktivní. Výsledek se ukládá do `REZIM_NOC`.

### 5.4 Výpočet výsledného jasu

Pokud je světlo vypnuté, výsledný jas `JAS_Lx` je 0 %. Pokud je zapnuté, použije se jedno z následujících nastavení:

- **Denní režim:** výchozí jas 100 %.
- **Noční režim:** výchozí jas podle `JAS_NOC_ZAKLAD`, například 20 %.
- **Individuální volba:** pokud má `JAS_DOCASNY_Lx` kladnou hodnotu, použije se tato hodnota bez ohledu na denní/noční režim.

Požadovaná hodnota je omezena blokem `LIMIT` na interval 0–100 %. Individuální hodnota 0 má v tomto programu speciální význam: **ruší individuální nastavení a obnovuje výchozí režim**. Neznamená povel ke zhasnutí, protože vypnutí světla je řešeno samostatně.

Uživatel může zadat vlastní hodnotu jasu nebo kliknout na předvolby **25 %, 50 %, 75 % a 100 %**. Tlačítko **Výchozí** zapíše do `JAS_DOCASNY_Lx` hodnotu 0.

### 5.5 Uzamčení individuálního jasu

Pro každý okruh existuje samostatný stav zámku `ZAMEK_JAS_Lx` a webový povel `WEB_ZAMEK_Lx`. Stejně jako u ovládání světel se přes `R_TRIG` vytvoří impuls a `XOR` přepne stav zámku mezi odemčeno a zamčeno.

Původní logika při vypnutí světla vynulovala individuální jas. Po doplnění zámku rozhoduje o jeho zachování podmínka:

```text
PONECHAT_JAS = SVETLO_Lx OR ZAMEK_JAS_Lx
```

- Světlo svítí: vlastní hodnota se zachová.
- Světlo nesvítí a zámek je zapnutý: vlastní hodnota se zachová.
- Světlo nesvítí a zámek je vypnutý: vlastní hodnota se vynuluje.

Díky tomu je možné například nastavit 75 %, zamknout jas, světlo vypnout a při následujícím zapnutí pokračovat s uloženými 75 %. Zámek nebrání samotnému vypnutí světla.

**Ukázka CFC zapojení zámku pro L1:**

<img width="879" height="367" alt="Mosaic Program" src="https://github.com/user-attachments/assets/6a9ba023-c32b-47b3-92fc-ae558cd81245" />


## 6. Webová vizualizace

### 6.1 Stránka Vizualizace

Hlavní stránka zobrazuje jednoduchý technický půdorys domu se všemi osmi místnostmi. V každé místnosti je žárovka, jejíž obrázek se mění podle skutečného stavu `SVETLO_Lx`. Klikací plocha nad obrázkem zapisuje povel do `WEB_Lx`.

Vpravo je panel centrálního ovládání se stavovým tlačítkem, indikací denního nebo nočního režimu, nastavením základního nočního jasu, začátkem a koncem nočního intervalu a aktuálním časem PLC.

<img width="1424" height="494" alt="Mosaic Půdorys" src="https://github.com/user-attachments/assets/7e420a1e-4ece-4277-9d32-8b02cb526358" />


### 6.2 Stránka Nastavení osvětlení

Druhá stránka obsahuje osm samostatných panelů. Každý panel zobrazuje žárovku, aktuální jas, pole pro přesné zadání vlastní hodnoty, tlačítka **Výchozí / 25 % / 50 % / 75 % / 100 %** a tlačítko pro uzamčení nebo odemčení vlastního jasu. V horní části je odkaz zpět na půdorys.

<img width="1477" height="864" alt="Mosaic Nastavení světel" src="https://github.com/user-attachments/assets/a3e178bd-5026-421e-863d-cdb9d74836b3" />


## 7. Testování

Testování probíhalo v simulaci PLC. Postupně byly ověřovány funkce regulace jasu, denního/nočního režimu, centrálního ovládání a zachování individuální hodnoty při zamknutí. Byla například ověřena hranice nočního intervalu a uchování hodnoty 75 % po vypnutí světla se zapnutým zámkem. Podle provedených zkoušek funguje uzamčení u všech osmi okruhů.

Podrobný přehled doložených testů a doporučených závěrečných zkoušek je uveden v souboru [TESTOVANI.md](TESTOVANI.md).

## 8. Videoukázka programu

https://github.com/user-attachments/assets/b0ed4df0-8ba3-4177-a04a-51fd3eaaf2dd

## 9. Videoukázka uživatelského rozhraní


https://github.com/user-attachments/assets/22e5ccca-17eb-4609-9683-534f0f290da8


## 10. Zhodnocení a možná rozšíření

Cíle projektu byly z hlediska řídicí logiky a simulované vizualizace splněny. Program umožňuje individuální i centrální ovládání, časové režimy, nastavení jasu a uzamčení vlastní intenzity.

V budoucnu by bylo možné systém rozšířit o fyzické připojení stmívatelných svítidel, další tlačítkové vstupy, snímače přítomnosti nebo měření spotřeby energie. Tato rozšíření však **nebyla součástí realizovaného a ověřeného modelu**.

## 11. Závěr

V ročníkové práci jsem navrhl a vytvořil řídicí program inteligentního osvětlení modelového rodinného domu pro osm světelných okruhů. Řešení bylo realizováno v prostředí Mosaic 2026.1 pomocí CFC a doplněno o dvě stránky webové vizualizace v nástroji WebMaker.

Program umožňuje samostatné a centrální spínání, časově řízený denní/noční režim, individuální regulaci jasu a jeho uzamčení. Funkce byly ověřovány v simulaci PLC. Projekt ukazuje možnosti využití programovatelného automatu při řízení osvětlení budov.

## 12. Citace

Mosaic - programování PLC. Online. Teco a.s. - Portál. Dostupné z: https://www.tecomat.cz/index.php/sw-nastroje/mosaic-programovani-plc. [cit. 2026-12-18].
+ AI (Teco AI nebo ChatGPT)

---
