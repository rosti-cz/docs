# Pages

Pages je služba pro hostování statických webů. Hodí se pro HTML, CSS, JavaScript, obrázky a další soubory, které není potřeba spouštět jako aplikaci v kontejneru.

## Vytvoření

Nový web vytvoříte v administraci v sekci **Pages**. Po vytvoření dostane automatickou doménu ve tvaru `nazev-1.rostiapp.cz`. Tato doména je ve stejném seznamu jako ostatní domény a můžete ji později odstranit, pokud v seznamu zůstane alespoň jedna jiná doména.

## Domény

Domény se spravují v detailu webu v záložce **Proxy**. Pole domén zobrazuje jednotlivé domény jako štítky; doménu potvrdíte mezerou nebo Enterem. Při psaní administrace nabízí volné domény, subdomény z vašich DNS zón a subdomény na naší testovací doméně `rostiapp.cz`. U domén ve zónách spravovaných v Roští umí po potvrzení automaticky vytvořit A a AAAA záznamy na náš load balancer a doménu přiřadit k Pages webu. Subdomény na `rostiapp.cz` se přiřadí bez vytváření DNS záznamů, ale konkrétní celá doména může být použitá jen u jedné aplikace, stacku nebo Pages webu. Domény mimo vaše zóny se přidají jako externě spravované a DNS musíte nastavit u svého poskytovatele. Zelené štítky označují domény v našich DNS zónách, modré subdomény na testovací doméně a oranžové externě spravované domény. Seznam domén nesmí zůstat prázdný.

Pokud je v seznamu alespoň dvojice domén, můžete v nastavení **Proxy** zapnout **Přesměrování na první doménu**. Všechny ostatní domény pak přesměrují návštěvníky na první doménu uvedenou v seznamu.

## Nahrávání souborů přes `rosticli`

Primární způsob nahrávání souborů je přes `rosticli`. Webové rozhraní slouží k vytvoření webu, zobrazení informací včetně využitého prostoru a aktuální ceny za 30 dní a správě domén; samotný obsah webu nahrajete z terminálu.

Základní postup:

```sh
rosticli login        # pouze při prvním použití
rosticli pages init   # vytvoří nebo propojí Pages web a uloží ho do .rostistate
rosticli pages push   # nahraje soubory z aktuálního adresáře
```

`pages init` se zeptá, zda chcete vytvořit nový web, nebo použít existující. Vybrané ID společnosti a webu uloží do `.rostistate`. Stavový soubor obsahuje informaci, že tento adresář patří ke službě Pages; příkazy pro stacky v takovém adresáři skončí chybou a naopak.

### Nahrání webu z jiného adresáře

Pokud generátor webu ukládá hotový web do adresáře `output/`, spusťte z kořene projektu jeden z těchto příkazů:

```sh
rosticli pages push --directory output/
rosticli pages push -d output/
```

Oba příkazy nahrají obsah adresáře přímo do kořene webu. Soubor `output/index.html` se zobrazí na adrese `/` a `output/assets/logo.svg` bude dostupný na `/assets/logo.svg`. Funguje i původní přepínač `--dir`.

Při běžném nahrávání zůstanou na webu i soubory, které už v adresáři `output/` nejsou. Pokud je chcete smazat, nejprve zkontrolujte seznam změn a potom spusťte synchronizaci:

```sh
rosticli pages push -d output/ --delete --dry-run
rosticli pages push -d output/ --delete
```

Přepínač `--delete` může odstranit i dříve nahrané soubory, které teď vylučujete pomocí `.rostiignore`.

### Vynechání souborů při nahrávání

Soubor `.rostistate` a soubory `.rostiignore` se nikdy nenahrávají. Další soubory můžete vynechat pomocí `.rostiignore`, který používá běžnou syntaxi podobnou `.gitignore`:

```gitignore
node_modules/
*.log
.env
```

Ve výchozím nastavení se ignore pravidla čtou ze souboru `./.rostiignore` v aktuálním adresáři. Jiný soubor určíte pomocí `--ignore-file`:

```sh
rosticli pages push -d output/ --ignore-file .deployignore
```

Pravidla se vyhodnocují vůči nahrávanému adresáři. Například při použití `-d output/` vynechá pravidlo `/draft.html` soubor `output/draft.html`.

### Vlastní chybová stránka 404

Do kořene nahrávaného webu vložte soubor `404.html`. Při nahrávání pomocí `rosticli pages push` patří vedle `index.html` v kořeni projektu. Pokud používáte `-d output/`, nechte generátor vytvořit soubor `output/404.html`.

Když návštěvník otevře neexistující adresu, Pages zobrazí obsah tohoto souboru a vrátí stavový kód HTTP 404. Adresa v prohlížeči zůstane stejná, proto u odkazů na styly a obrázky používejte cesty od kořene webu, například `/assets/style.css`.

```html
<!doctype html>
<html lang="cs">
  <meta charset="utf-8">
  <title>Stránka nenalezena</title>
  <h1>Tuto stránku jsme nenašli.</h1>
  <a href="/">Zpět na úvodní stránku</a>
</html>
```

Pokud na webu není `404.html`, Pages pro neznámé cesty dál používá `index.html`, pokud existuje. To se hodí pro aplikace, které směrují požadavky v prohlížeči. Pro návrat k tomuto chování odstraňte `404.html` i z webu, například příkazem `rosticli pages delete 404.html`.

### Mezipaměť prohlížeče

V administraci otevřete svůj web v **Pages → Proxy → Mezipaměť prohlížeče**. U každé skupiny můžete nastavit dobu platnosti od 0 do 31 536 000 sekund (jeden rok). Výchozí hodnota **Nikdy** (`0`) posílá hlavičku `Cache-Control: no-store`. Kladná hodnota nastaví `public, max-age` na zadaný počet sekund.

Stejné nastavení můžete změnit v terminálu. Příkaz `set` mění pouze vybranou skupinu.

```sh
rosticli pages cache list
rosticli pages cache list --json
rosticli pages cache get images
rosticli pages cache set images 86400
rosticli pages cache set scripts 3600
rosticli pages cache set scripts never
```

| Skupina | Na co se vztahuje |
| --- | --- |
| `404` | Odpovědi se stavem HTTP 404 včetně vlastní chybové stránky |
| `hashed` | Soubory s hashem v názvu, například `app.12ab34cd.js` |
| `documents` | HTML, HTM, XML a JSON |
| `scripts` | CSS, JS, MJS a CJS |
| `images` | AVIF, BMP, GIF, ICO, JPEG, JPG, PNG, SVG a WebP |
| `fonts` | EOT, OTF, TTF, WOFF a WOFF2 |
| `other` | Ostatní soubory |

Skupina `hashed` má přednost před příponou. Pages rozpozná 8 až 64 šestnáctkových znaků mezi tečkou nebo pomlčkou a poslední příponou. Při kladné době platnosti přidá i `immutable`. Při každé změně obsahu proto změňte i název souboru. Nové nasazení ani zkrácení doby platnosti nevymaže kopie, které už mají návštěvníci uložené v prohlížeči.

#### Výjimky v souboru .rostiheaders

Soubor `.rostiheaders` vložte do kořene nahrávaného webu. Při použití `rosticli pages push -d output/` tedy patří do `output/.rostiheaders`.

```text
/assets/config.json
  Cache-Control: no-store

/assets/*
  Cache-Control: public, max-age=3600

/data.json
  Cache-Control: no-cache
```

**První odpovídající pravidlo má přednost před skupinou**, a to i pro odpovědi 404. V příkladu se `/assets/config.json` neukládá, zatímco ostatní soubory v `/assets/` mají platnost jednu hodinu. Cesta rozlišuje velká a malá písmena. Parametry za otazníkem se ignorují. Jedna hvězdička může zastoupit i více úrovní adresářů. Prázdné řádky a řádky začínající `#` se ignorují.

Podporovaná je pouze hlavička `Cache-Control` s hodnotou `no-store`, `no-cache` (před použitím ověřit aktuálnost) nebo `max-age=N` s volitelným `public,` před hodnotou a `, immutable` za ní. Platí stejný rozsah sekund jako u skupin. Soubor může mít nejvýše 32 KiB a 100 pravidel. Chybné pravidlo způsobí odmítnutí souboru.

Pro zrušení výjimek nahrajte prázdný soubor nebo spusťte `rosticli pages delete .rostiheaders`. Samotné smazání místního souboru při běžném nahrání ponechá jeho vzdálenou kopii na webu.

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
