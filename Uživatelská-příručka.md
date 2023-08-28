Uživatelská příručka slouží jako návod pro uživatele, ve kterém je popsána konfigurace prostředí a jak testy spustit.

# 1. Konfigurace prostředí
Před samotném spuštěním automatických testů musí uživatel nakonfigurovat prostředí, ve kterém testy budou běžet. Pro správné fungování testovací aplikace uživatel musí splnit všechny kroky, které jsou popsány v této kapitole.

## 1.1 Python
Základem před spuštěním automatických testů je mít nainstalován skriptovací jazyk Python. Na oficiálních stránkách https://www.python.org/downloads uživatel stáhne instalační soubor a nainstaluje ho na zařízení, ve kterém budou testy spuštěny. Po nainstalování skriptovacího jazyka si uživatel může ověřit verzi přes příkaz `python --version`. Testovací aplikace byla vyvíjena na verzi Pythonu 3.9.6 a je kompatibilní od této verze výše.

## 1.2 Knihovny jazyka Python
V projektu testovací aplikace uživatel najde soubor s názvem `requirements.txt`. Soubor obsahuje seznam knihoven s jejich verzemi, které jsou nezbytně nutné pro správné chování testovací aplikace. Knihovny se mohou nainstalovat jednotlivě standardním příkazem v Pythonu `pip install [název_pluginu]`. Další možností je nainstalovat knihovny najednou přes příkaz `pip install -r requirements.txt`, ale příkaz musí být provolán na stejné cestě jako se nachází soubor se seznamem knihoven.

## 1.3 Konfigurační soubor config.ini
Testovací projekt obsahuje konfigurační soubor, pomocí kterého uživatel může nastavovat různé parametry pro automatické testy. Na prvních řádcích konfiguračního souboru jsou autentizační parametry, pod kterými se budou automatické testy přihlašovat do služeb poskytující elektronické zdroje. Dalším parametrem je URL adresa, kterou automaty budou používat při přihlašování do služeb přes proxy (typicky EZproxy). Předposledním parametrem v konfiguračním souboru lze přepínat mezi normálním režimem a režimem VPN. S režimem VPN se automatické testy spoléhají na připojení do služby z univerzitní IP adresy. Tudíž bez potřeby zadávání přihlašovacích údajů a samotného přihlášení do služby. Poslední konfigurační nastavení je o povolení/zakázání notifikací

```
[USER]
name = shibboleth_login
password = ***

[PROXY]
proxy_url = https://proxy.example.com/login?url=

[VPN]
isEnabled = False

[NOTIFICATION]
isEnabled = True
email = notification_receiver@example.com
```
Ukázka konfiguračního souboru config.ini elektronickou poštou s výsledky automatických testů. Při povolení notifikací uživatel vyplní emailovou adresu, na kterou se výsledky automatů budou posílat.

# 2 Spouštění testů
Spouštění automatických testů je za pomocí pluginu pytest. Uživatel se naviguje do složky projektu s testovací aplikací. Než uživatel spustí automatické skripty, je potřeba vyplnit parametry v konfiguračním souboru config.ini, který je popsán výše. Je několik možností, jak testy spouštět. Hromadné spuštění testů začne po zavolání obecného příkazu `python -m pytest` v kořenovém adresáři testovací aplikace. Spustí se všechny testy, který mají předponu anebo koncovku `_test` v názvu třídy automatického testu. Pokud uživatel chce spustit konkrétní automatický skript, obohatí příkaz `python -m pytest` názvem daného automatu a cestou k němu. Příkaz s názvem konkrétního automatu je uveden níže. Automaty jsou rozdělené ve složkách.

`python -m pytest Tests/Services/academic_search_complete_ebsco_test.py`

# 3 Parametry spouštění a pytest.ini
Testovací aplikace umožňuje spouštět automatické testy v různých režimech a s různým nastavením. Tyto režimy a nastavení se provádějí přidáním parametrů do příkazového řádku při spuštění aplikace. Příkaz uvedený níže je obohacen o několik argumentů pro nastavení a spuštění testů. Jelikož pro uživatele je náročné vyplňovat tyto argumenty při každém spuštění, plugin pytest umožňuje tyto argumenty uložit do souboru pytest.ini. Tyto argumenty budou načteny ze souboru a použity při zavolání obecného příkazu `python -m pytest`. Argumenty se vyplňují ručně k parametru addopts. Dalším parametrem v souboru pytest.ini testovací aplikace je markers, kterým jsou označeny automaty běžící v režimu VPN.

Ukázka souboru pytest.ini:
```
[pytest]
addopts = --browser=firefox –force-flaky –headed -n 5
markers =
    vpn: vpn mark for running on vpn
```

## 3.1 Parametry pro pytest
Samotný plugin pytest nabízí mnoho parametrů, které lze použít v příkazové řádce při spouštění testů. Prvním důležitým parametrem je `--headed`, který umožňuje pustit testy v grafickém okně. Bez uvedení tohoto parametru testy běží v headless režimu, ve kterém jsou spuštěny na pozadí bez zobrazení grafického rozhraní webového prohlížeče. Dalším parametrem je `--browser`, ve kterém uživatel specifikuje webový prohlížeč pro automatické testy. Hodnoty jsou chromium, firefox anebo webkit. Existují další příkazové parametry, díky kterým uživatel může ovlivnit běh testů a jejich výstup. Například testy se můžou spustit ve zpomaleném režimu, pro každý test se může zaznamenávat video jeho provádění, případně záznam obrazovky při neúspěchu a další možnosti.

Příkaz s různými parametry:
`python -m pytest --headed --browser=firefox --force-flaky -n 5`

## 3.2 Parametr pro flaky
Testovací aplikace obsahuje plugin flaky, díky kterému lze označit nestabilní automaty. Takto označené automaty se v případě selhání pustí několikrát. K označení automatů se používají dekorátory v Pythonu. V případě pluginu flaky vypadá dekorátor takhle `@flaky(max_runs=3)`. V tomto případě se automat spustí opakovaně maximálně třikrát, pokud bude automat nestabilní. V testovací aplikaci nejsou dekorátory označeny žádné automaty, ale ověřená metoda je spustit testy s globálně nastaveným atributem `--force-flaky`. Takto jsou všechny testy považovány za nestabilní a v případě selhání se test pustí znova. K nestabilitě může dojít například zpomalením internetové sítě anebo jiných okolností, které dopředu neznáme.

## 3.3 Parametr pro xdist
Díky pluginu xdist je uživatel schopen pustit testovací sadu paralelně. Tím se ušetří čas na provedení všech testů a k dosažení rychlejší zpětné vazby od služeb poskytující elektronické zdroje. Pro paralelní spuštění uživatel zadá do příkazové řádky atribut `-n` a hodnotu `auto` anebo konkrétní počet procesů. V případě `-n auto` režimu plugin vytvoří počet procesů podle výkonu počítače, na kterém jsou testy provozovány. Procesy jsou oddělené a v jednom procesu může běžet právě jeden automat. Po skončení testování se výsledky automatů z každého procesu shromáždí a uloží jako jeden celek.

## 4 Výsledky testů a report_sent.txt
Po každém běhu testovací sady jsou výsledky testů shromážděny a vyexportovány do HTML souboru. V projektu jsou HTML soubory s výsledky uloženy ve složce `htmlReports`. Jakmile automatický test narazí na chybu při svém běhu, vyfotí aktuální zobrazenou stránku na obrazovce a uloží v podobě obrázku. Záznamy obrazovky neúspěšných automatů jsou uloženy v testovacím projektu ve složce screenshots.
Tyto záznamy obrazovky se nacházejí i v HTML reportu s výsledky automatů.
Testovací aplikace obsahuje soubor `report_sent.txt`, ve kterém se ukládá seznam spadlých automatů. Upozorňující email s výsledky automatických skriptů je poslán, jakmile je do souboru se seznamem spadlých automatů je uložen nový záznam o neúspěšném automatu. Pokud v aktuálním testovacím běhu spadnou automaty, které jsou už obsažené v souboru `report_sent.txt`, email s výsledky se nepošle. Uživatel v tomto případě bude upozorňován pouze na nově neúspěšné automaty. Tento mechanismus předchází zahlcení emailové schránky adresáta. Uživatel může soubor ručně upravovat.