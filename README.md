# Obsazení IT vybavení

Rezervace počítačové učebny, Chromebooků a tabletů pro školy, které používají Microsoft 365. Nahrazuje sdílenou tabulku v Excelu. Učitel klikne do volné hodiny, vybere třídu a je zapsaný. Dva kolegové si tak už nenaplánují stejné tablety na stejnou hodinu.

### [▶ Vyzkoušet testovací režim](https://tadeasfirich.github.io/rezervace-it/test/)

Bez přihlášení a s vymyšlenými daty. Za pět minut zjistíte, jestli se vám to do školy hodí.

![Rezervace na dva týdny dopředu](docs/rezervace.png)

## Co aplikace umí

- **Dva týdny dopředu.** Učitelé vidí nadcházející týden a týden po něm. O víkendu se tabulka sama posune a starý týden se uloží. Nic se nekopíruje.
- **Zápis na dva kliky.** Volné políčko → třída → Zapsat. Příjmení se doplní ze školního účtu.
- **Víc hodin najednou.** Třeba Chromebooky na celý den: vyberete hodiny a ke každé přiřadíte třídu (6.B, 6.B, 8.A…).
- **Žádné přepisování.** Kdo se zapíše dřív, má přednost. Když se dva trefí do stejné vteřiny, druhému aplikace řekne, kdo ho předběhl.
- **Stálý rozvrh pod zámkem.** Pravidelnou výuku, třeba informatiku v počítačové učebně, zadá správce jednou a propíše se do všech týdnů. Učitelé ji nepřepíšou. Správce může hodinu výjimečně uvolnit jen pro jeden den.
- **Prázdniny a svátky.** Státní svátky aplikace zná sama. Prázdniny a ředitelská volna naimportujete z harmonogramu školního roku.
- **Statistiky po měsících** jen pro správce: kdo které vybavení využívá a které třídy s ním pracují. Stálý rozvrh se počítá zvlášť, aby šli učitelé férově porovnat.
- **Funguje na telefonu i tabletu.**

<img src="docs/mobil.png" alt="Zobrazení na telefonu" width="260">

## Vyzkoušejte si to

[Testovací režim](https://tadeasfirich.github.io/rezervace-it/test/) je plnohodnotná aplikace bez přihlášení. Všechno, co v něm uděláte, zůstává jen ve vašem prohlížeči a nikam se neodesílá.

Nahoře přepínáte, kým jste:

- **správce Horák** vidí Statistiky, Nastavení a archiv starších týdnů,
- **učitelka Nováková** vidí to, co uvidí běžný učitel: dva týdny a návod.

Co stojí za vyzkoušení:

1. Zapište se jako učitelka do volné hodiny.
2. Klikněte na hodinu se zámkem nebo na cizí zápis a podívejte se, co aplikace dovolí.
3. Zapište Chromebooky na celý den přes **+ Zapsat víc hodin tento den**.
4. Jako správce otevřete **Statistiky** a **Nastavení → Stálé rezervace**.
5. Vyzkoušejte **Nastavení → Dny bez výuky → Importovat** se souborem [`priklady/dny-bez-vyuky-2026-27.csv`](priklady/dny-bez-vyuky-2026-27.csv).

Do původního stavu ukázku vrátíte v **Nastavení → Data**.

![Zápis více hodin najednou](docs/vic-hodin.png)

## Jak to funguje

| Část | Kde běží | Kdo se tam dostane |
|---|---|---|
| Stránka aplikace | GitHub Pages (zdarma) | Kdokoli s odkazem, ale bez přihlášení uvidí jen tlačítko Přihlásit se. Stránka žádná data neobsahuje. |
| Přihlášení | Microsoft 365 vaší školy | Jen účty vaší školy |
| Zápisy a nastavení | Dva seznamy na SharePointu vaší školy | Jen ti, komu dáte přístup na SharePoint web aplikace. Žák s platným školním účtem uvidí „Sem mají přístup jen učitelé“. |

Nemáte žádný server ani databázi. Neplatíte žádné předplatné. Data zůstávají ve školním Microsoft 365.

## Nasazení ve vaší škole

**Budete potřebovat:**

- účet **globálního správce** školního Microsoft 365 (kvůli souhlasu v kroku 3),
- účet na [GitHubu](https://github.com/signup) (zdarma),
- asi 45 minut.

Nic se neinstaluje. Všechno se dělá v prohlížeči.

### Krok 1: Vlastní kopie aplikace na GitHubu

1. Přihlaste se na GitHub a na stránce tohoto repozitáře klikněte vpravo nahoře na **Fork** → **Create fork**. Název `rezervace-it` ponechte.
2. Ve své kopii otevřete **Settings → Pages**. U Source zvolte **Deploy from a branch**, větev **main**, složku **/ (root)** a dejte **Save**.
3. Za pár minut aplikace poběží na `https://VAS-UCET.github.io/rezervace-it/`, kde `VAS-UCET` je vaše jméno na GitHubu. Tuhle adresu budete potřebovat v kroku 3.

Dokud v kroku 4 nevyplníte `config.js`, přihlášení nebude fungovat. To je v pořádku. Testovací režim na `…/rezervace-it/test/` funguje hned.

### Krok 2: Web na SharePointu

Tady se budou ukládat zápisy. Kdo má přístup na tento web, smí rezervovat.

1. Otevřete SharePoint (z nabídky aplikací Microsoft 365) a zvolte **+ Vytvořit web** → **Komunikační web** → prázdná šablona.
2. Název například `Rezervace IT`. Adresu webu si zkopírujte, třeba `https://VASESKOLA.sharepoint.com/sites/RezervaceIT`.
3. Na novém webu: ozubené kolo **Nastavení** → **Oprávnění webu** → **Sdílet web**.
4. Napište název skupiny učitelů, vyberte úroveň **Upravit**, zrušte **Odeslat e-mail** a dejte **Přidat**. Stejně přidejte vedení, případně asistenty.

Nepřidávejte skupinu všech zaměstnanců ani žáků. Jako autor webu jste jeho vlastník, to stačí.

Podklady Microsoftu: [Vytvoření webu](https://support.microsoft.com/cs-cz/office/vytvo%C5%99en%C3%AD-webu-na-sharepointu-4d1e11bf-8ddc-499d-b889-2b48d10b1ce8), [Sdílení webu](https://support.microsoft.com/cs-cz/office/sd%C3%ADlen%C3%AD-webu-958771a8-d041-4eb8-b51c-afea2eae3658).

### Krok 3: Registrace aplikace v Microsoft Entra

Tím školnímu Microsoftu řeknete, že vaše stránka smí přihlašovat vaše uživatele.

1. Otevřete [entra.microsoft.com](https://entra.microsoft.com) → **Registrace aplikací** (App registrations) → **Nová registrace**.
2. Název `Rezervace IT`. U podporovaných typů účtů zvolte **Pouze jeden tenant**.
3. U identifikátoru URI pro přesměrování zvolte platformu **Jednostránková aplikace (SPA)** a zadejte adresu z kroku 1, přesně i s lomítkem na konci: `https://VAS-UCET.github.io/rezervace-it/`
4. Klikněte **Zaregistrovat**. Na stránce Přehled si zkopírujte **ID aplikace (klienta)** a **ID adresáře (tenanta)**.
5. Vlevo otevřete **Oprávnění rozhraní API** → **Přidat oprávnění** → **Microsoft Graph** → **Delegovaná oprávnění**. Zaškrtněte `Sites.ReadWrite.All` a `Sites.Manage.All` (`User.Read` už tam je) a potvrďte.
6. Klikněte **Udělit souhlas správce pro …** a potvrďte. U všech tří oprávnění se objeví zelená fajfka.

Delegovaná oprávnění znamenají, že aplikace smí jen to, co smí přihlášený člověk sám. Učitel se přes ni nedostane nikam, kam nemá přístup už teď. `Sites.Manage.All` je potřeba jen jednou na vytvoření seznamů v kroku 5. Potom ho můžete odebrat.

Podklady Microsoftu: [Registrace aplikace](https://learn.microsoft.com/cs-cz/entra/identity-platform/quickstart-register-app), [URI přesměrování](https://learn.microsoft.com/cs-cz/entra/identity-platform/how-to-add-redirect-uri), [Souhlas správce](https://learn.microsoft.com/cs-cz/entra/identity/enterprise-apps/grant-admin-consent).

### Krok 4: Vyplnit config.js

1. Ve své kopii na GitHubu otevřete soubor `config.js` a klikněte na tužku (**Edit this file**).
2. **Smažte celý obsah** (jsou v něm údaje autorovy školy) a vložte tohle:

```js
window.REZERVACE_IT = {
  tenantId: 'ID adresáře (tenanta) z kroku 3',
  clientId: 'ID aplikace (klienta) z kroku 3',
  web: 'https://VASESKOLA.sharepoint.com/sites/RezervaceIT',
  spravce: 'vas.email@vaseskola.cz',
  domena: 'vaseskola.cz',
};
```

3. Doplňte svoje hodnoty mezi apostrofy a dejte **Commit changes**.

| Hodnota | Co tam patří |
|---|---|
| `tenantId`, `clientId` | Dvě ID z kroku 3 |
| `web` | Adresa SharePoint webu z kroku 2 |
| `spravce` | Váš školní e-mail. Hlavní správce, který aplikaci poprvé připraví. |
| `domena` | Část e-mailu za zavináčem. Jen nápověda pro přihlašovací okno. |

Žádná z hodnot není heslo. Soubor může být veřejně na GitHubu.

### Krok 5: První spuštění

1. Otevřete `https://VAS-UCET.github.io/rezervace-it/` a přihlaste se svým školním účtem.
2. Objeví se **První spuštění**. Klikněte **Připravit aplikaci**. Na SharePointu vzniknou seznamy `RezervaceIT_Zapisy` a `RezervaceIT_Nastaveni` a uloží se výchozí nastavení: čtyři zařízení, devět vyučovacích hodin a třídy 1.A–9.B.
3. Vyzkoušejte to s jedním kolegou. Ať se přihlásí a zapíše. Zkuste i přihlášení žákovským účtem: má skončit hláškou, že přístup mají jen učitelé.

### Krok 6: Svátky, prázdniny a ředitelská volna

V dnech bez výuky se nedá rezervovat a stálý rozvrh se v nich nepočítá do statistik.

**Státní svátky** aplikace zná sama, včetně Velkého pátku a Velikonočního pondělí. Nic nezadáváte. Seznam pro aktuální školní rok uvidíte v **Nastavení → Dny bez výuky**.

**Prázdniny a ředitelská volna** naimportujete z harmonogramu školního roku. Otevřete **Nastavení → Dny bez výuky** → **Importovat z harmonogramu nebo CSV** a zvolte jednu ze dvou cest:

**A) Zkopírovat harmonogram.** Otevřete harmonogram školy (Word, Excel nebo PDF), označte celou tabulku, zkopírujte ji a vložte do okna importu. Pak klikněte **Načíst**. Aplikace najde řádky s daty a ukáže náhled. Řádky, ve kterých je slovo „prázdniny“ nebo „volno“, zaškrtne sama. Ostatní akce, třeba třídní schůzky, nechá nezaškrtnuté. Zkontrolujte náhled a dejte **Přidat vybrané**.

Rozumí zápisům jako `29. - 30. 10. 2026`, `23. 12. 2026 - 03. 01. 2027`, `01. 07. - 31. 08. 2027` nebo `16. 11. 2026`.

**B) Soubor CSV.** Jeden řádek = jedno volno, sloupce oddělené středníkem:

```
Název;Od;Do
Ředitelské volno;16.11.2026;16.11.2026
Podzimní prázdniny;29.10.2026;30.10.2026
Vánoční prázdniny;23.12.2026;2.1.2027
```

- Data můžete psát jako `29.10.2026`, `29. 10. 2026` i `2026-10-29`. U jednoho dne stačí vyplnit jen „Od“.
- Diakritika funguje v UTF-8 i ve formátu, který ukládá český Excel („CSV oddělený středníkem“).
- Vzor s celostátními prázdninami na rok 2026/27 je v [`priklady/dny-bez-vyuky-2026-27.csv`](priklady/dny-bez-vyuky-2026-27.csv). **Jarní prázdniny** (liší se podle okresu) a **ředitelská volna** do něj doplňte sami.

Opakovaný import nic nezdvojí, co už v seznamu je, se přeskočí. Na začátku dalšího školního roku jen naimportujete nový harmonogram. Staré záznamy nevadí. Kdo je chce pryč, má v Nastavení tlačítko **Odebrat všechny**. Jednotlivý den přidáte i ručně ve stejné sekci.

![Import dnů bez výuky z harmonogramu](docs/import.png)

### Krok 7: Doladit a pustit mezi učitele

V **Nastavení** (vidí ho jen správci) si upravte:

- **Stálé rezervace:** pravidelnou výuku, kterou učitelé nemají přepsat. Při změně rozvrhu vyplňte „Platí do“ a založte novou, aby starší statistiky zůstaly správně.
- **Zařízení:** názvy, kde jsou uložená, barvy a pořadí. Přidat jde i další sada tabletů.
- **Hodiny a třídy:** časy vyučovacích hodin a třídy vaší školy.
- **Správci:** další kolegy, kteří mají vidět Nastavení a Statistiky.

Pak pošlete učitelům odkaz. Návod pro ně je přímo v aplikaci v záložce **Návod**.

## Bezpečnost a soukromí

- Data leží jen v Microsoft 365 vaší školy, ve dvou SharePoint seznamech. Aplikace nemá vlastní server a nic nesbírá.
- Do aplikace se dostane jen ten, kdo má přístup na SharePoint web. Přístup řídíte na jednom místě.
- Učitelé vidí jen dva aktuální týdny. Statistiky, archiv a nastavení vidí jen správci.
- Zámky a role hlídá aplikace. Kdo by seznam otevřel přímo na SharePointu, mohl by ho ručně upravit, stejně jako sdílený Excel. Chcete-li tomu zabránit, nastavte seznamu `RezervaceIT_Nastaveni` vlastní oprávnění: členům webu nechte jen **Čtení**. Správci aplikace pak musí být zároveň vlastníky webu.
- Přihlašovací knihovnu Microsoftu (MSAL) stránka načítá z veřejné CDN jsDelivr.

## Když něco nejde

| Hláška | Příčina a řešení |
|---|---|
| `AADSTS50011` (redirect URI mismatch) | Adresa v kroku 3 se neshoduje s adresou aplikace. Musí sedět do písmene, včetně lomítka na konci, a platforma musí být SPA. |
| `AADSTS65001` nebo žádost o souhlas | Chybí souhlas správce z kroku 3, bod 6. |
| Web na SharePointu nebyl nalezen | Překlep v hodnotě `web` v config.js. |
| Sem mají přístup jen učitelé (u učitele) | Učitel není ve skupině, kterou jste v kroku 2 přidali na web. |
| První spuštění: nemáte právo vytvářet seznamy | Nejste vlastník webu, nebo v registraci chybí `Sites.Manage.All` se souhlasem správce. |

## Aktualizace na novou verzi

Aplikace je jediný soubor `index.html`. Když tu vyjde nová verze, stáhněte z tohoto repozitáře nový `index.html` a nahrajte ho do své kopie (**Add file → Upload files**, přepíše se). Váš `config.js` ani data na SharePointu se tím nezmění.

## Licence

[MIT](LICENSE). Aplikaci můžete zdarma používat, upravovat i šířit dál. Stačí ponechat informaci o autorovi. Je poskytována tak, jak je, bez záruky.
