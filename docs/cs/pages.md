# Pages

Pages je služba pro hostování statických webů. Hodí se pro HTML, CSS, JavaScript, obrázky a další soubory, které není potřeba spouštět jako aplikaci v kontejneru.

## Vytvoření

Nový web vytvoříte v administraci v sekci **Pages**. Po vytvoření dostane automatickou doménu ve tvaru `nazev-1.rostiapp.cz`. Tato doména je ve stejném seznamu jako ostatní domény a můžete ji později odstranit, pokud v seznamu zůstane alespoň jedna jiná doména.

## Správa souborů

V detailu Pages webu otevřete záložku **Soubory Pages**. Můžete procházet adresáře a načíst, upravit nebo smazat jednotlivé soubory. Editor pracuje s textem v UTF-8 a s binárními soubory v kódování base64 do velikosti 1 MiB. Pro větší soubory použijte rosticli nebo REST API.

## Domény

Domény se spravují v detailu webu v záložce **Proxy**. Pole domén zobrazuje jednotlivé domény jako štítky; doménu potvrdíte mezerou nebo Enterem. Při psaní administrace nabízí volné domény, subdomény z vašich DNS zón a subdomény na naší testovací doméně `rostiapp.cz`. U domén ve zónách spravovaných v Roští umí po potvrzení automaticky vytvořit A a AAAA záznamy na náš load balancer a doménu přiřadit k Pages webu. Subdomény na `rostiapp.cz` se přiřadí bez vytváření DNS záznamů, ale konkrétní celá doména může být použitá jen u jedné aplikace, stacku nebo Pages webu. Domény mimo vaše zóny se přidají jako externě spravované a DNS musíte nastavit u svého poskytovatele. Zelené štítky označují domény v našich DNS zónách, modré subdomény na testovací doméně a oranžové externě spravované domény. Seznam domén nesmí zůstat prázdný.

Wildcard domény (například `*.example.com`) podporují HTTPS, pokud jejich DNS zóna patří stejné firmě jako web Pages a používá jmenné servery Roští. U externího DNS zůstávají pouze na HTTP. Stav certifikátu a případné chyby uvidíte v záložce **Proxy**; obnova probíhá automaticky. Wildcard certifikát nepokrývá samotnou doménu `example.com` ani více úrovní subdomén.

Pokud je v seznamu alespoň dvojice domén, můžete v nastavení **Proxy** zapnout **Přesměrování na první doménu**. Všechny ostatní domény pak přesměrují návštěvníky na první doménu uvedenou v seznamu.

V detailu webu Pages na záložce **Proxy** můžete nezávisle zapnout nebo vypnout **HTTP/2** a **HTTP/3**. Oba protokoly jsou ve výchozím stavu zapnuté. Kliknutím na **Uložit** použijete volbu pro všechny domény. Vypnutím obou protokolů zůstane HTTPS dostupné přes HTTP/1.1. V REST API a MCP odpovídají přepínačům pole `http2` a `http3`. Vynechaná pole se nemění.

V záložce **Proxy** můžete nastavit také **HSTS** pro všechny domény webu. Prohlížeč si po úspěšném připojení přes HTTPS zapamatuje, že má po zadanou dobu používat pouze HTTPS. Jakmile ověříte funkční HTTPS na všech doménách, začněte krátkou dobou a postupně ji prodlužujte. Hodnota 0 vypne odesílání hlavičky HSTS. Prohlížeče mohou dříve uloženou hodnotu používat až do jejího vypršení.

Přes REST API změňte nastavení požadavkem `PUT /api-n/{company_id}/pages/{page_id}/proxy` s tělem například `{"hsts": 3600}`. Hodnota je v sekundách. Pokud pole `hsts` vynecháte, použije se dosavadní nastavení. Stejné pole nabízí nástroj MCP `update_page_proxy`.

### Správa domén přes CLI

Domény Pages lze spravovat stejně jako domény stacků:

```sh
rosticli pages domains list
rosticli pages domains list --json
rosticli pages domains add www.example.cz
rosticli pages domains add '*.example.cz'
rosticli pages domains remove old.example.cz
```

Příkazy používají aktivní target z `.rostistate`, případně `default`. Jiný target určíte pomocí `--target production`. Mimo projekt lze zadat `--page-id 456` a případně `--company-id 123`; bez společnosti CLI vyhledá web mezi dostupnými firmami.

Přidání domény v zóně spravované v Roští nabídne vytvoření chybějících A/AAAA záznamů. U externího DNS vyžaduje potvrzení a DNS nastavíte u svého poskytovatele. `add --no-input` přeskočí dotazy i změny DNS, ale ověření dostupnosti a oprávnění pro wildcard proběhne vždy. Wildcard vyžaduje zónu vlastněnou stejnou firmou a autoritativní DNS Roští.

Odebrání vyžaduje potvrzení; `remove --no-input` ho přeskočí, `rm` je alias pro `remove`. DNS záznamy zůstanou zachované, stejně jako pořadí ostatních domén a nastavení přesměrování. Poslední doménu nelze odebrat — nejprve přidejte jinou. Příkazy vyžadují podporu API pro kontrolu domén a volitelné vytváření DNS záznamů.

Nastavení přesměrování zobrazíte a změníte přímo přes CLI:

```sh
rosticli pages domains settings
rosticli pages domains settings --json
rosticli pages domains get redirect-to-first
rosticli pages domains set redirect-to-first true
rosticli pages domains set redirect-to-first 0
```

`get` vypíše pouze `true` nebo `false` a konec řádku, takže jej lze použít
ve skriptech. `settings --json` vrací objekt s klíčem `redirect_to_first`.
`set` přijímá `true`, `false`, `1` nebo `0` a nevyžaduje potvrzení.
Pro zapnutí jsou potřeba alespoň dvě domény; cílem je první doména z
`domains list`. Seznam domén a jeho pořadí zůstanou zachované.
Všechny tyto příkazy podporují `--target`, `--page-id` a `--company-id`.
HSTS pro Pages nastavíte v administraci. Příkazy výše spravují přesměrování na první doménu.

## Nahrávání souborů přes `rosticli`

Primární způsob nahrávání souborů je přes `rosticli`. Webové rozhraní slouží k vytvoření webu, zobrazení informací včetně využitého prostoru a aktuální ceny za 30 dní a správě domén; samotný obsah webu nahrajete z terminálu.

Základní postup:

```sh
rosticli login        # pouze při prvním použití
rosticli pages init   # vytvoří nebo propojí Pages web a uloží ho do .rostistate
rosticli pages push   # nahraje soubory z aktuálního adresáře
```

`pages init` se zeptá, zda chcete vytvořit nový web, nebo použít existující. Vybrané ID společnosti a webu uloží do `.rostistate`. Stavový soubor obsahuje informaci, že tento adresář patří ke službě Pages; příkazy pro stacky v takovém adresáři skončí chybou a naopak.

Pokud chcete nahrávat jiný adresář než aktuální, použijte `--dir`:

```sh
rosticli pages push --dir dist
```

Soubor `.rostistate` a soubory `.rostiignore` se nikdy nenahrávají. Další soubory můžete vynechat pomocí `.rostiignore`, který používá běžnou syntaxi podobnou `.gitignore`:

```gitignore
node_modules/
*.log
.env
```

Ve výchozím nastavení se ignore pravidla čtou ze souboru `./.rostiignore` v aktuálním adresáři. Jiný soubor určíte pomocí `--ignore-file`:

```sh
rosticli pages push --dir dist --ignore-file .deployignore
```

### Více prostředí pomocí targetů

Stejně jako u stacků můžete v jednom adresáři spravovat více Pages webů, například `production` a `staging`:

```sh
rosticli pages init --target production
rosticli pages init --target staging
rosticli pages targets
rosticli pages set-target production
rosticli pages push
rosticli pages push --target staging
```

`pages targets` vypíše dostupné targety a označí aktivní target hvězdičkou. `pages set-target production` změní aktivní target pro další příkazy. `--target` slouží jako jednorázové přepsání aktivního targetu.

Target od lokálního adresáře odpojíte příkazem:

```sh
rosticli pages unlink --target staging
```

Odpojení nesmaže web v Pages, odstraní pouze lokální vazbu v `.rostistate`. Celý stavový soubor odstraníte pomocí `rosticli pages unlink --all`.

### Správa obsahu

Vzdálené soubory vypíšete příkazem:

```sh
rosticli pages files
rosticli pages files assets
```

Obsah smažete pomocí `pages delete`. Bez cesty smaže celý obsah webu, ale web samotný v systému zůstane:

```sh
rosticli pages delete              # smaže vše po potvrzení
rosticli pages delete assets/app.js
rosticli pages delete --path assets --path old.html
rosticli pages delete --force      # bez potvrzení
```

Informace o webu, doménách a využitém prostoru zobrazíte příkazem:

```sh
rosticli pages info
rosticli pages info --json
rosticli pages info --page-id 456 --company-id 123
```

Všechny weby dostupné pod vaším tokenem vypíšete pomocí:

```sh
rosticli pages list
```

Alternativně můžete použít REST API.

Příklad nahrání souboru přes REST API:

```sh
curl --fail --silent --show-error \
  -X PUT \
  "https://admin.rosti.cz/api-n/123/pages/456/files/index.html" \
  -H "X-API-Key: VAS_API_TOKEN" \
  -H "Content-Type: application/octet-stream" \
  --data-binary "@index.html"
```

Stažení souboru:

```sh
curl --fail --silent --show-error \
  "https://admin.rosti.cz/api-n/123/pages/456/files/index.html" \
  -H "X-API-Key: VAS_API_TOKEN" \
  -o index.html
```

Smazání souboru:

```sh
curl --fail --silent --show-error \
  -X DELETE \
  "https://admin.rosti.cz/api-n/123/pages/456/files/index.html" \
  -H "X-API-Key: VAS_API_TOKEN"
```

`123` je ID společnosti a `456` je ID webu v Pages. Obě hodnoty najdete v URL administrace.
