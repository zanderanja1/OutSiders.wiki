# Dokumentacija študentskega projekta

## Povzetek projektnih specifikacij

Projekt je namenjen razvoju spletne aplikacije, ki omogoča prikaz turističnih lokacij in podatkov. Rešitev je zasnovana na MERN (MongoDB, Express.js, React, Node.js) tehnološkem skladu. Spletna stran omogoča prikaz turističnih destinacij na zemljevidu in podrobne informacije o posamezni lokaciji. Poleg tega ima sistem funkcionalnosti za urejanje podatkov, ki so dostopne administratorjem. Vključene so tudi statistične informacije o številu lokacij na območjih ter prikaz bližine koordinat na zemljevidu.

## Opredelitev namena študentskega projekta

Namen študentskega projekta je razviti spletno aplikacijo, ki bo omogočala uporabnikom ogled turističnih lokacij, pridobivanje informacij o njih ter dodatne funkcionalnosti, kot so filtriranje podatkov, statistični prikazi in upravljanje z administrativnimi opravili.

**Glavne funkcionalnosti za uporabnike:**
- Ogled turističnih lokacij: Uporabnikom omogočiti ogled turističnih lokacij na zemljevidu ali v seznamu ter dostop do podrobnih informacij o posamezni lokaciji.
- Filtriranje podatkov: Uporabnikom omogočiti filtriranje turističnih lokacij glede na različne kriterije, kot so kategorija, ocena, razdalja, časovno obdobje itd.
- Statistični prikazi: Uporabnikom omogočiti pregled statističnih podatkov o turističnih lokacijah, kot so povprečna ocena, pogostost obiskov, priljubljenost itd.

**Dodatne funkcionalnosti za administratorja:**
- Upravljanje z administrativnimi opravili: Administratorju omogočiti dodajanje, urejanje in brisanje turističnih lokacij ter upravljanje s podatki o regijah, kategorijah, ocenah itd.
- Dodajanje turističnih atrakcij: Administratorju omogočiti dodajanje novih turističnih atrakcij v sistem, vključno s podrobnimi informacijami in slikami.
- Urejanje turističnih atrakcij: Administratorju omogočiti urejanje obstoječih podatkov o turističnih atrakcijah, kot so opisi, slike, ocene, razdalje itd.

S temi funkcionalnostmi želimo uporabnikom omogočiti preprost dostop do informacij o turističnih lokacijah, hkrati pa zagotoviti administratorju orodja za upravljanje in nadzor nad podatki. Dodatne funkcionalnosti, kot so filtriranje podatkov in statistični prikazi, bodo uporabnikom omogočile bolj prilagojen in informativen prikaz turističnih destinacij.

## Ciljna skupina uporabnikov

Glavne skupine uporabnikov so turisti in drugi ljudje, ki iščejo informacije o turističnih destinacijah. Spletna aplikacija bo zadovoljila njihove potrebe po prikazu lokacij na zemljevidu, dostopu do podrobnih informacij ter statističnih podatkov.

## Opis rešitve

Rešitev je zasnovana kot spletna aplikacija, razvita s pomočjo MERN sklada. Glavni cilj je omogočiti uporabnikom enostaven dostop do informacij o turističnih lokacijah. Nasloviti želimo potrebe uporabnikov tako, da omogočimo prikaz lokacij na zemljevidu, podrobne informacije o posamezni lokaciji ter statistične podatke o številu lokacij na določenem območju.

## Funkcionalne zahteve

### Ključne funkcionalnosti

1. Prikaz zemljevida: Uporabnikom se omogoča ogled zemljevida, na katerem so označene turistične lokacije.

2. Prikaz podrobnosti o lokacijah: Uporabnikom je na voljo seznam turističnih lokacij, ki vključuje podrobnosti o posamezni lokaciji, kot so opis, slike, ocene in ocena dostopnosti.

3. Urejanje podatkov za administratorja: Administratorju je omogočeno urejanje podatkov o regijah, okrožjih, mestih ter koordinatah lokacij.

4. Statistični prikaz: Na spletni strani je na voljo stran s statističnimi podatki, ki prikazujejo število turističnih lokacij na posameznih regijah.

5. Prikaz bližine koordinat: Uporabnikom omogočen prikaz bližine določenih atrakcij na točkovnem diagramu.

## Sistemske zahteve

### Struktura podatkovne baze

Struktura podatkovne baze vključuje uporabo zbirke (collection) z imenom "map". V tej zbirki so podatki hierarhično organizirani in zajemajo regije, mesta, okrožja ter turistične atrakcije. 

- Regija: Vsaka regija ima lastnost "ime" (name), ki opisuje ime regije.
- Mesto: Vsako mesto vsebuje identifikator regije (region id) in lastnost "ime" (name), ki predstavlja ime mesta.
- Okrožje: Okrožje vsebuje identifikator mesta (city id) in lastnost "ime" (name), ki opisuje ime okrožja.
- Turistična atrakcija: Podatki o turističnih atrakcijah vključujejo lastnosti "ime" (name) ter identifikator okrožja (district id), ki določa pripadnost atrakcije določenemu okrožju.

Uporaba takšne strukture podatkovne baze omogoča organiziranje podatkov na hierarhičen način, kar olajšuje iskanje in dostop do potrebnih informacij. Hierarhična struktura pripomore k hitremu in učinkovitemu iskanju turističnih lokacij glede na regijo, mesto, okrožje ter povezanost med njimi. 

Uporaba MongoDB kot podatkovne baze prinaša tudi določene prednosti. MongoDB je dokumentna baza, ki omogoča fleksibilno shranjevanje podatkov v formatu JSON dokumentov. Ta prilagodljivost omogoča enostavno razširjanje podatkovne sheme ter učinkovito upravljanje z nestrukturiranimi podatki, ki so pogosti pri turističnih atrakcijah. Poleg tega je MongoDB znana po visoki skalabilnosti, hitrosti in odpornosti na napake, kar zagotavlja zanesljivo delovanje aplikacije tudi ob večjem številu uporabnikov in podatkov.

### Prednosti ustvarjanja domenskega specifičnega jezika (DSL)

Ustvarjanje domensko specifičnega jezika (DSL) za razčlenjevanje podatkov v format GeoJSON prinaša številne prednosti:

1. **Prilagodljivost**: DSL omogoča oblikovanje konstrukcij, ki so prilagojene specifičnim potrebam naše aplikacije. To pomeni, da lahko ustvarimo izraze in ukaze, ki natančno ustrezajo podatkom, ki jih želimo razčleniti v format GeoJSON. S tem dosežemo boljšo natančnost in učinkovitost pri obdelavi podatkov.

2. **Berljivost**: DSL lahko oblikujemo tako, da je berljiv in razumljiv vsem. S tem omogočimo, da lahko tudi drugi člani ekipe razumejo in sodelujejo pri ustvarjanju podatkov za aplikacijo.

3. **Enostavnost uporabe**: S pomočjo DSL se poenostavi proces razčlenjevanja podatkov v format GeoJSON. Konstrukti, kot so "City", "District", "Building" in "Attraction", imajo jasno določeno strukturo, kar omogoča lažje in hitrejše ustvarjanje podatkovnih vnosov.

4. **Konsistentnost**: Z uporabo DSL lahko dosežemo večjo konsistentnost in enotnost pri oblikovanju podatkov v formatu GeoJSON. Z definiranjem jasnih pravil in konstrukcij se izognemo napakam in zagotovimo, da so vsi podatki ustrezno oblikovani.

5. **Lažje vzdrževanje**: Uporaba DSL omogoča lažje vzdrževanje aplikacije in podatkov. Če je potrebno spremeniti strukturo ali dodati nove konstrukte, je to mogoče storiti na enem mestu v DSL, kar olajša posodabljanje in izboljšanje aplikacije.

Povzetek DSL in teh konstrukcij omogoča naši aplikaciji učinkovito in natančno razčlenjevanje podatkov v format GeoJSON. DSL nam prinaša prilagodljivost, berljivost, enostavnost uporabe, konsistentnost ter olajša vzdrževanje in posodabljanje aplikacije. S tem dosežemo boljše obvladovanje turističnih podatkov ter izboljšano uporabniško izku

### Parser za pridobivanje podatkov in shranjevanje v podatkovno bazo

Za pridobivanje podatkov in shranjevanje v podatkovno bazo uporabljamo parser, ki je razvit v jeziku Kotlin. Ta parser omogoča zajem podatkov iz spletnih strani in njihovo shranjevanje v našo podatkovno bazo. Poleg tega uporablja tudi Google Maps API za pridobivanje koordinat turističnih atrakcij.

Najprej parser pridobi informacije o turističnih atrakcijah iz spletnih strani, ki so vključene v naš seznam virov podatkov. Z uporabo Kotlinove knjižnice za analizo HTML strani Skrape.It, parser prepozna ustrezne elemente na spletni strani, kot so ime atrakcije, ime kraja, regijo in bližnjo okolico. 

Nato parser uporabi Google Maps API za pridobivanje geografskih koordinat turističnih atrakcij na podlagi njihovih naslovov. To omogoča natančno prikazovanje lokacije atrakcij na zemljevidu.

Pred shranjevanjem podatkov v podatkovno bazo, parser omogoča ogled in urejanje podatkov preko lastne aplikacije. Ta aplikacija, ki je del parserja, omogoča uporabnikom, da pregledajo in uredijo pridobljene podatke ter izvedejo morebitne popravke ali dodajo morebitne mankajoče informacije. To zagotavlja, da so podatki točni in ustrezno urejeni pred shranjevanjem v podatkovno bazo.

Poleg tega parser lahko generira tudi vzorčne podatke za namene testiranja ali izpolnitve začetne vsebine podatkovne baze. Generiranje vzorčnih podatkov omogoča hitro in enostavno ustvarjanje podatkov za prikazovanje v aplikaciji, ne da bi morali ročno vnesti vse podatke.


***


To je povzetek specifikacij študentskega projekta, ki opredeljuje namen, opis rešitve in funkcionalne zahteve aplikacije. Na podlagi teh specifikacij bo izveden razvoj in implementacija spletne aplikacije, ki bo zadovoljila potrebe uporabnikov ter omogočila prikaz turističnih lokacij in pripadajočih podatkov.