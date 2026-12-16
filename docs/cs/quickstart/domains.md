# 4. Domény

!!! warning "Proč jsou Aplikace zastaralé"
    Aplikace jsou zastaralé. Pro nové projekty doporučujeme [Hosting - Stacky](../stacks/quickstart.md). Stacky jsou modernější služba s AI-kompatibilním toolingem. Existující Aplikace zůstávají podporované.

Pokud zůstatek kreditu v peněžence nestačí na odhadovanou cenu registrace nebo transferu, administrace tuto informaci zobrazí už při ověření dostupnosti domény spolu s odkazem na nákup kreditu.

Roští umí hostovat DNS zóny pro vaše domény, což je preferovaný způsob, jak k nám domény nasměrovat. Novou doménu můžete zkusit registrovat přímo v administraci v sekci **DNS → Registrovat**. Formulář ukazuje aktuálně podporované doménové koncovky, například `.cz`. Zobrazená cena zahrnuje registraci a první prodloužení; při výběru více let formulář přičte prodloužení za každý další rok. Pokud registrátor cenu vrátí v jiné měně než má firma nastavenou, formulář zobrazí cenu registrátora i odhadovanou platbu z peněženky v měně firmy. Před transferem domény si administrace vyžádá časově omezenou cenovou nabídku a zobrazí cenu před zaplacením. Administrace při registraci vytvoří DNS zónu, zapne DNSSEC, předá klíče registrátorovi a doménu zaplatí z kreditu firmy. Pokud DNSSEC klíče ještě nejsou připravené, registrace se neodešle a platba se nestrhne. Po úspěšné registraci vám registrátor může poslat e-mail s dalšími odkazy k ověření doménového kontaktu. V přehledu DNS je u registrované domény uveden počet zbývajících dní registrace; po najetí myší se zobrazí přesné datum expirace. Automatické prodlužování není zapnuté: 30 dní před expirací dostanou všichni aktivní členové firmy e-mail se seznamem domén k prodloužení. Stále si ale můžete vybrat i vlastního registrátora, třeba takového, který má domény nebo služby, které jinde dostupné nejsou.

V detailu domény se přes tlačítko **Změnit jmenné servery** dostanete do formuláře pro jejich úpravu. Každý jmenný server má vlastní řádek; po vyplnění posledního prázdného řádku formulář automaticky přidá další. Zadávejte plně kvalifikované názvy serverů; změna se uloží až poté, co ji registrátor potvrdí. Pokud doménu převádíte k jinému registrátorovi, v detailu zvolte převod domény, potvrďte odemknutí a ihned si uložte zobrazený autorizační kód. Kód se v administraci neukládá a při zobrazení nemusí být ještě dostupný, pokud jej registr posílá asynchronně.

Registrace a transfery domén jsou zatím v beta verzi. Podporujeme omezenou sadu TLD a některé části stále doplňujeme. Pro registrace spolupracujeme s [RealtimeRegister](https://www.realtimeregister.com/) a [OpenProvider](https://www.openprovider.com/), což jsou společnosti sídlící v EU.

## Nasměrování NS záznamů domény na naše DNS servery

Než začneme, tak přejdeme do administrace, do sekce **DNS** a klikneme na **Přidat zónu bez registrace domény**. Tím řekneme NS serverům na Roští, že mají odpovídat na požadavky na záznamy k této doméně.

![Rozhraní pro DNS zóny](../../imgs/domains_1.png)

Klikneme na tlačítko *Přidat zónu bez registrace domény*.

![Nová zóna](../../imgs/domains_2.png)

Vyplníme název naší domény bez www.

![Vytvořená zóna](../../imgs/domains_3.png)

Zóna je připravená pro hosting na Roští, takže pokud u nás budete mít na této doméně jen webovou aplikaci, nemusíte nic dalšího řešit a můžete přejít k samotné registraci domény. Případně můžete DNS záznamy upravit jak potřebujete. Například přidat MX a TXT záznamy pro email nebo další A, AAAA či CNAME záznamy webové aplikace.

Do pole **Jméno** zadejte pouze jméno DNS záznamu, například `_dmarc` nebo `@` pro kořen zóny. Pokud vám poskytovatel poslal celý řádek TXT záznamu, zadejte typ, TTL a text do samostatných polí.

Po přidání, úpravě nebo smazání DNS záznamu přes administraci, REST API nebo MCP se změna automaticky odešle ke zveřejnění na našich DNS serverech. Samostatné potvrzení celé zóny není potřeba. Projevení změny u ostatních poskytovatelů pak závisí na DNS cache a nastaveném TTL.

Pokud doménu registrujete u jiného registrátora, při registraci nastavte jeho NS servery na NS servery Roští.cz, konkrétně na:

* ns1.rosti.cz
* ns2.rosti.cz

U registrace CZ domény je možné použít místo NS serverů tzv. *NSSET*, který je pro Roští *ROSTICZ*, čímž se vyhnete opisování adres výše.

Po zaplacení domény by měla být doména spravovaná našimi NS servery a ve výchozím nastavení na nich bude fungovat *domena.cz* a *www.domena.cz*, kde *domena.cz* nahraďte za jméno registrované domény.

Posledním krokem je nasměrování této nové domény do aplikace vytvořené v předchozích částech. Je to krok společný pro možnost nastavení A/AAAA záznamů a tak přeskočte trochu níže na *Nasměrování domény na aplikaci*.

## Nastavení A/AAAA záznamů u domény s DNS zónou mimo Roští.cz

Je možné, že k nám nechcete dávat zónu vaší domény a proto můžete nasměrovat doménu a její subdomény ručně přímo na náš load balancer. Jeho adresy jsou:

| Typ záznamu | IP adresa            |
|-------------|----------------------|
| A           | 185.58.41.93         |
| AAAA        | 2a01:430:144::2      |

Po nastavení DNS záznamů stačí přejít do parametrů aplikace a přidělit doménu či domény ke konkrétní aplikaci, což je popsané v další sekci.

## Nasměrování domény na aplikaci

Aby byla doména nasměrovaná do konkretní aplikace, musíme ji u aplikace nastavit v administraci, konkrétně v kartě *Parametry*.

![Parametry aplikace](../../imgs/domains_4.png)

Tady doménu a případně její www variantu nebo další subdomény dopíšeme do pole *Domény*. Pole zobrazuje jednotlivé domény jako štítky; doménu potvrdíte mezerou nebo Enterem. Administrace při psaní nabízí volné domény, subdomény z vašich DNS zón a subdomény na naší testovací doméně `rostiapp.cz`. U domén ve zónách spravovaných v Roští umí po potvrzení automaticky vytvořit A a AAAA záznamy na náš load balancer a doménu přiřadit k aplikaci. Subdomény na `rostiapp.cz` se přiřadí bez vytváření DNS záznamů, ale konkrétní celá doména může být použitá jen u jedné aplikace, stacku nebo Pages webu. Domény mimo vaše zóny se přidají jako externě spravované a DNS musíte nastavit u svého poskytovatele. Zelené štítky označují domény v našich DNS zónách, modré subdomény na testovací doméně a oranžové externě spravované domény. Než změnu potvrdíme, můžeme ještě aktivovat HTTPS, nastavit HSTS nebo změnit balíček.

V detailu aplikace na záložce **Domény** při zapnutém HTTPS můžete nezávisle zapnout nebo vypnout **HTTP/2** a **HTTP/3**. Oba protokoly jsou ve výchozím stavu zapnuté. Kliknutím na **Uložit** použijete volbu pro všechny domény. Vypnutím obou protokolů zůstane HTTPS dostupné přes HTTP/1.1. V REST API a MCP odpovídají přepínačům pole `http2` a `http3`. Vynechaná pole se nemění.

Wildcard doménu, například `*.example.com`, můžete přidat v nové administraci přes **Přidat doménu** u aplikace, stacku nebo webu Pages. U vlastní DNS zóny administrace vytvoří wildcard A/AAAA záznamy, u externího DNS je nastavte u svého poskytovatele. Wildcard HTTPS je dostupné, pokud DNS zóna patří stejné firmě jako aplikace, stack nebo web Pages a veřejné DNS odkazuje na jmenné servery Roští. Pro externí DNS zůstává wildcard doména pouze na HTTP. Administrace zobrazí stav přípravy certifikátu i případné chyby. U již přiřazené wildcard domény po zapnutí podpory uložte nastavení proxy, aby se ověřila DNS zóna a povolilo vydání certifikátu. Certifikát pro `*.example.com` nepokrývá samotnou doménu `example.com` ani hlubší názvy jako `a.b.example.com`. Pokud zóna obsahuje nepublikované změny DNS, nejprve je potvrďte nebo zrušte; vydávání a obnova certifikátu je automaticky nezveřejní.

Je možné, že změny v DNS chvíli potrvají, ale během hodiny by mělo vše fungovat. Doménu, kterou jsme vám dali na testování, můžete používat dál nebo ji smazat.

Než se pustíte do zkoumání co všechno dalšího Rošté umí, mrkněte na poslední část tohoto průvodce, která vám ukáže, [jak použít nástroj rosticli](../stacks/rosticli-push.md).

## Když registrace selže

Pokud registrátor prokazatelně odmítne registraci (například kvůli neplatné
poštovní adrese kontaktu), administrace zobrazí srozumitelný důvod a stav vrácení
kreditu. Vrátí se přesně původně odečtený kredit, pouze jednou. DNS zóna zůstává
zachována. Stav „Vrácení kreditu se zpracovává“ znamená, že administrace ještě
dokončuje potvrzení mezi službami; zatím registraci neopakujte.

Po dokončení vrácení kreditu použijte „Opravit kontakt a opakovat“. Zkontrolujte
adresu v kontaktech domény a uložte opravu. Potom znovu ověřte dostupnost domény,
získejte novou nabídku registrace a potvrďte její aktuální cenu. Nový pokus má
vlastní platbu; původní neúspěšný pokus se znovu nespouští. Registrátor může
odmítnout adresu bez označení konkrétního pole, proto zkontrolujte celou adresu.

Pokud výsledek registrátora není jistý, administrace jej nejdříve prověří.
Samotná časová prodleva nebo nenalezení domény ještě neznamenají odmítnutí.
V takovém případě registraci ani platbu neopakujte a podle zobrazeného stavu
kontaktujte podporu. Nezaregistrovanou doménu nelze prodloužit ani převést ven.
