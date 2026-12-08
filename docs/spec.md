# Vocaboo – specifikace

Webová aplikace na učení slovíček. Uživatel si skládá vlastní slovníky (např. podle seriálů), přidává do nich slovíčka a nechává se z nich zkoušet s ručně volenými intervaly opakování.

---

## 1. Cíle a principy

- **Jednoduchost:** MVP má obsahovat jen to nutné, další funkce přibývají po fázích.
- **Mobil i počítač:** responzivní UI navržené mobile-first, instalace na plochu (PWA, bez offline režimu).
- **Data na serveru:** jeden účet, víc zařízení a všude stejný stav bez zvláštní synchronizace.
- **Jedno slovíčko = jeden stav opakování:** i když je ve více slovnících.
- **Logika mimo views:** business logika patří do `services.py`, aby šlo později přidat API (mobilní aplikace, Vue apod.).

---

## 2. Technologie

| Oblast | Volba |
|---|---|
| Jazyk | Python 3.13, správa přes `uv` |
| Backend | Django 6.1 |
| Frontend | Django šablony + HTMX (případně Alpine.js na drobnou interaktivitu) |
| Databáze | PostgreSQL pro produkci **i pro vývoj** (lokálně nainstalovaný, bez Dockeru), aby se vývoj choval stejně jako produkce. SQLite se nepoužívá. |
| Autentizace | Vestavěná Django auth, přihlášení **e-mailem** |
| CSS | **Pico.css** (bez build kroku) |
| Nasazení | MVP běží **jen lokálně**. Později vlastní malý server. |

### Struktura projektu (návrh)

```
vocaboo/
├── config/            # Django project (settings, urls, wsgi)
├── accounts/          # custom User model, registration, login, settings
├── vocabulary/        # languages, decks, terms
│   └── services.py    # add term, dedup, move deck...
├── study/             # test sessions, review states, review log
│   └── services.py    # pick next card, check answer, schedule
├── templates/
├── static/
└── docs/
```

---

## 3. Pojmy

| Pojem | Význam |
|---|---|
| **Slovník (Deck)** | Složka slovíček. Může mít podslovníky (strom). |
| **Slovíčko (Term)** | Dvojice „cizí výraz ↔ překlad“. Patří uživateli, ne slovníku. |
| **Zařazení (DeckTerm)** | Vazba slovíčka na slovník, včetně kontextu (věta, díl). |
| **Směr** | `F→N` (cizí → rodný, `hello → ahoj`) nebo `N→F` (rodný → cizí, `ahoj → hello`). |
| **Stav opakování (ReviewState)** | Kdy se má slovíčko v daném směru znovu ukázat. Každý směr má vlastní. |
| **Režim testu** | Volný, striktní (psaní), výběr z 6. |

---

## 4. Datový model

### 4.1 Language
Seznam jazyků, spravuje se přes Django admin.

| Pole | Typ | Poznámka |
|---|---|---|
| `code` | char(2), unique | kód **ISO 639-1**, ukládá se malými písmeny: `cs`, `en`, `de`… |
| `name` | char | „Čeština“, „Angličtina“… |

Počáteční jazyky (datová migrace): `cs` Čeština, `en` Angličtina, `es` Španělština. Typické páry: EN → CS, ES → CS. Od 2026-11-02 další migrace přidává `uk` Ukrajinština (`vocabulary/0012_ukrainian`). Téhož dne `vocabulary/0013_more_languages` jen pro slovníky (bez překladu aplikace a bez slovníku aplikace): `de` Němčina, `fr` Francouzština, `it` Italština, `pl` Polština, `ru` Ruština; portugalština, slovenština, nizozemština a japonština/čínština/korejština záměrně ne (malá poptávka, u asijských jazyků znaky a čtení). Každý jazyk má ukázku pro prázdné pole (`VARIANT_SAMPLES`).

Pozor: čeština je `cs`, ne `cz` (`CZ` je kód země, ne jazyka).

Do budoucna lze rozšířit na **BCP 47** (`en-GB`, `en-US`), pokud bude potřeba rozlišovat varianty jazyka, např. kvůli výslovnosti přes TTS.

### 4.2 User (vlastní model)

Vlastní User model (`accounts.User`, dědí z `AbstractUser`) se zakládá **hned na začátku projektu**, ještě před první migrací. Dodatečná výměna User modelu je v Djangu velmi pracná. Nastavení uživatele jsou přímo na něm, samostatná tabulka `UserSettings` není potřeba.

Přihlašuje se **e-mailem**: `email` je unikátní a `USERNAME_FIELD = "email"`.

**Registrace** (od 2026-10-20): na přihlašovací stránce *Vytvořit účet* (`/accounts/register/`): e-mail, dvakrát heslo, *Můj jazyk* (od 2026-11-02; předvyplněný: jazyk zvolený přepínačem pod přihlášením, jinak první jazyk prohlížeče, který je v tabulce jazyků, i když do něj aplikace není přeložená — italský prohlížeč → Italština, stránka anglicky; nakonec jazyk stránky) a kód pozvánky, když je nastavený `VOCABOO_REGISTRATION_CODE` (prázdný = registrace otevřená všem; porovnává se bez ohledu na velká písmena a mezery okolo). Účet vznikne vypnutý (`is_active=False`) s jazykem aplikace podle stránky (`ui_language`) a rodným jazykem z pole *Můj jazyk* (`native_language`; nová registrace neověřeného účtu ho přepíše) a na e-mail přijde **šestimístný kód** (model `EmailVerification`: hash kódu, čas odeslání, špatné pokusy). Kód se zadá na `/accounts/verify/`, pak se účet zapne a uživatel je rovnou přihlášený. **První slovníček** (od 2026-11-02, `dictionary/starter.py`): když rodný jazyk není angličtina (`NATIVE`: cs, de, es, fr, it, pl, ru, uk; slova slovníčku má slovník aplikace ve všech těchto jazycích, de/fr/it/pl/ru jen je, balíček `2026-11-02-2`; názvy slovníků a popis v jazyce uživatele z překladů aplikace) a uživatel ještě nemá žádný slovník, vznikne po ověření ukázkový strom ze slovníku aplikace, aby nový účet nezačínal prázdný: *Angličtina – první slovníček* › *Zvířata* (7 slov) a *Jídlo* › *Ovoce* (5) a *Zelenina* (4), celkem 16; každý slovník má jiný počet, aby bylo vidět, jak se čísla sčítají. Názvy jsou v rodném jazyce uživatele (`translation.override`), slova jsou pevné klíče pojmů s větami (`origin=dictionary`), chybějící se přeskočí. K tomu jedno odložené slovo *squirrel* ve Zvířatech (aby se ukázala karta „odložené čeká na překlad“) a v popisu kořene krátké vysvětlení složek. Pak je to normální slovník uživatele, nic se v něm samo nemění. Pole *Chci se učit* záměrně není: aplikace funguje pro jakýkoli jazyk, ukázka je vždy anglická. Kód platí 15 minut, nový jde poslat jednou za minutu, po 5 špatných pokusech je potřeba nový. Přihlášení k neověřenému účtu se správným heslem pošle nový kód a otevře stránku ověření. Registrace s e-mailem existujícího účtu ukáže stejnou stránku a majiteli přijde upozornění s odkazem na nové heslo (stránka neprozradí, které e-maily mají účet); znovu registrace neověřeného účtu přepíše heslo a pošle nový kód. Skryté pole `website` chytá roboty. Neověřené účty starší 7 dní maže `cleanup_unverified` (cron). Účet vypnutý v adminu (bez `EmailVerification`) se registrací ani přihlášením nezapne.

**Zapomenuté heslo**: odkaz na přihlašovací stránce, Django `PasswordResetView` (odkaz do e-mailu platí 24 hodin, pro neznámý e-mail se nic nepošle, ale stránka vypadá stejně). Přihlášený uživatel si heslo změní v Nastavení › Účet › Změnit heslo (`/settings/password/`, staré heslo + dvakrát nové, ostatní přihlášení se odhlásí). Admin může účty zakládat i ručně (`createsuperuser` / Django admin).

**E-maily**: SMTP z proměnných `VOCABOO_EMAIL_*` (třeba Gmail s heslem aplikace), bez `VOCABOO_EMAIL_HOST` a s `DJANGO_DEBUG=1` se vypíšou do konzole; texty jsou šablony v `accounts/templates/accounts/email/` a `templates/registration/` v jazyce stránky.

Pole navíc oproti `AbstractUser`:

| Pole | Typ | Poznámka |
|---|---|---|
| `native_language` | FK Language | výchozí rodný jazyk: předvyplní se u nového slovníku; při registraci z pole *Můj jazyk* (předvyplněné jazykem stránky), pak se uloží „Mluvím“ každého nově založeného slovníku (od 2026-10-31 už není v Nastavení, uživateli přišlo zbytečné) |
| `default_direction` | enum | `F2N` / `N2F` / `MIXED` |
| `show_suggestions` | bool, výchozí `True` | návrhy překladu při přidávání i úpravě slovíčka (5.2), vypíná se v Nastavení |
| `show_other_meanings` | bool, výchozí `True` | další významy ze slovníku na zadní straně kartičky (6.4) |
| `autoplay_pronunciation` | bool, výchozí `True` | přečíst cizí slovo samo (F→N hned, N→F po otočení) |
| `autoplay_content` | `word` / `sentence`, výchozí `word` | co se přečte: slovo, nebo celá věta (bez věty slovo) |
| `show_ipa` | bool, výchozí `False` | zápis výslovnosti (IPA) na kartičce a v detailu slovíčka |
| `show_intervals` | bool, výchozí `False` | pod tlačítky hodnocení v testu, kdy slovíčko přijde znovu |
| `seen_test_help` | bool, výchozí `False` | okno *Jak test funguje* už zavřel, neotevře se samo |
| `seen_tutorial` | bool, výchozí `False` (dřívější účty `True`) | průvodce na přehledu už zavřel, neotevře se sám |
| `strict_ignore_case` | bool | default `True` (fáze 2) |
| `strict_ignore_diacritics` | bool | default `False` (fáze 2) |
| `strict_allow_typo` | bool | default `False`, tolerance 1 překlepu (fáze 2) |

### 4.3 Deck

| Pole | Typ | Poznámka |
|---|---|---|
| `owner` | FK User | |
| `parent` | FK Deck, null | `null` = kořenový slovník |
| `name` | char | |
| `description` | text, blank | |
| `foreign_language` | FK Language | jazyk, který se učím (v UI „Chci se naučit“) |
| `native_language` | FK Language | jazyk překladu (v UI „Mluvím“) |
| `position` | int | pořadí mezi sourozenci, nižší číslo je výš |
| `created_at` | datetime | |

Výchozí řazení: `position`, potom `name`.

Pravidla:
- Strom má **max. 5 úrovní** (kořen = úroveň 1).
- **Každý uzel může mít slovíčka i podslovníky.** Složka a slovník se nerozlišují, např. „Seriály“ může být čistě složka, nebo obsahovat i vlastní slovíčka.
- Podslovník **musí mít stejný jazykový pár** jako rodič. Pár se ukládá na každý slovník (kvůli jednoduchým dotazům), při vytvoření se převezme z rodiče a nejde změnit. Shodu hlídá servisní vrstva.
- Slovník lze přesunout pod jiného rodiče jen se stejným jazykovým párem. Nesmí vzniknout cyklus (slovník pod vlastním potomkem) a nesmí se překročit limit hloubky (počítá se i hloubka přesouvaného podstromu).
- Název je unikátní v rámci jednoho rodiče, **bez ohledu na velikost písmen** (`HIMYM` = `himym`). Jedno omezení `UniqueConstraint(Lower(name), owner, parent, nulls_distinct=False)` pokryje i kořenové slovníky: PostgreSQL 15+ umí `NULLS NOT DISTINCT`, takže dva kořeny se stejným názvem neprojdou.
- Oba jazyky musí být různé (omezení v databázi).
- V UI se jazyky jmenují **„Chci se naučit“** a **„Mluvím“** (srozumitelnější než „cizí / rodný“ nebo „zdrojový / cílový“, které by se v testu oběma směry pletly).
- Nový slovník se zařadí na konec mezi sourozence.
- Potomky slovníku dohledává funkce v `services.py` (jednoduché procházení stromu). Žádná knihovna typu `django-mptt` nebo `treebeard`. Kdyby to bylo pomalé, přejde se na rekurzivní dotaz (CTE).

Příklad struktury:
```
Angličtina (EN → CS)
├── Seriály
│   ├── HIMYM
│   └── Big Bang Theory
└── Filmy
    └── Shrek
```

Zobrazení:
- U kořenového slovníku se za názvem ukazuje jazykový pár velkými písmeny, např. **Angličtina (EN → CS)**. Podslovníky pár dědí, takže se u nich ve stromu neopakuje. V detailu slovníku a v nastavení testu se zobrazuje vždy.
- **Strom složek** (📂 / 📁 slovník s podslovníky, 📄 slovník bez nich) s čarami vlevo. Server pošle první úroveň otevřenou a hlubší složky zavřené; prohlížeč si pamatuje každé otevření a zavření (`localStorage` `vocaboo.openFolders`, id slovníku → otevřeno ano/ne, smazané slovníky se zapomenou), takže strom vypadá po testu stejně. Bez nastavení. Při přetahování se zavřená složka po 0,7 s nad ní sama otevře.
- Počty ve stromu se počítají včetně podslovníků a slovíček celkem hned za názvem, např. `Seriály (124)`, a když něco čeká, i počet k opakování v téže závorce: `Seriály (124 ↻ 8)`, `↻ 8` o něco menší (titulek „8 k opakování“); počet k opakování celkem je v šedém řádku pod nadpisem *Slovníky* („37 k opakování“).
- V detailu slovníku je **drobečková navigace**: `Angličtina › Seriály › HIMYM`.
- **Přetahování ve stromu na přehledu** (SortableJS jen pro samotné tažení): během tažení se řádky nehýbou, jen se ukazuje cíl. **Střed řádku** = vložit dovnitř (řádek se zvýrazní, funguje i u slovníku bez podslovníků), **horní / dolní okraj** = zařadit před / za (ukáže se čára). Řádky dřív při tažení uhýbaly a do složky se nedalo trefit. Myší hned, na dotykovém displeji po podržení zhruba 0,3 s, aby šlo normálně scrollovat. Uloží se hned po puštění; server zkontroluje pravidla a při chybě se strom vrátí a ukáže se hláška.
- Záloha pro ovládání klávesnicí: šipky ↑ ↓ u podslovníků v detailu slovníku a akce „Přesunout“.
- Akce se slovníkem (upravit, přesunout, smazat, přidat podslovník) jsou v detailu slovníku.

### 4.4 Term

| Pole | Typ | Poznámka |
|---|---|---|
| `owner` | FK User | |
| `foreign_language` | FK Language | |
| `native_language` | FK Language | |
| `main_foreign` | char | kopie textu hlavní cizí varianty (viz 4.5), slouží jen pro unikátní omezení |
| `main_native` | char | kopie textu hlavního překladu (viz 4.5), spolu s `main_foreign` slouží pro unikátní omezení |
| `note` | text, blank | |
| `origin` | enum | `manual` / `translated` / `voice` / `import` |
| `created_at` | datetime | |
| `example_sentence` | text, blank | příkladová věta k **významu** (**budoucí fáze**, plní se z předgenerovaného slovníku, viz 5.2) |

Samotné texty slovíčka nejsou na `Term`, ale v `TermVariant` (4.5).

Unikátnost: `(owner, foreign_language, native_language, Lower(main_foreign), Lower(main_native))`, tedy unikátní omezení nad výrazy `Lower()`, které Django podporuje přímo. Pole `main_foreign` a `main_native` jsou záměrná drobná duplicita dat: díky němu databáze spolehlivě zablokuje duplicitní slovíčko, i kdyby v kódu byla chyba nebo se ukládalo souběžně ze dvou zařízení. Nastavuje je servisní vrstva při každé změně hlavních variant.

**Homonyma** (`palm` = dlaň / palma, `present` = dárek / přítomnost / prezentovat) jsou **samostatná slovíčka** a rozlišuje je **překlad** (žádné zvláštní pole na rozlišení):
```
palm  ↔ dlaň
palm  ↔ palma
```
Varianty `palm ↔ dlaň; palma` by byly špatně, protože `dlaň` ≠ `palma`. Varianty jsou jen pro synonyma.

### 4.5 TermVariant
Texty slovíčka. Každá strana (cizí i rodná) může mít **víc variant**.

| Pole | Typ | Poznámka |
|---|---|---|
| `term` | FK Term | |
| `side` | enum | `F` (cizí) / `N` (rodná) |
| `text` | char | text tak, jak ho uživatel napsal (po učesání, viz níže), např. `Čau` |
| `position` | int | pořadí na dané straně, `0` = hlavní varianta |

Unikátnost: `(term, side, Lower(text))`, takže jedno slovíčko nemůže mít stejnou variantu dvakrát.

Každé slovíčko musí mít aspoň jednu variantu na každé straně (hlídá servisní vrstva).

Příklad: slovíčko `hello; hi` ↔ `Ahoj; čau`

| term | side | text | position |
|---|---|---|---|
| 100 | F | hello | 0 |
| 100 | F | hi | 1 |
| 100 | N | Ahoj | 0 |
| 100 | N | čau | 1 |

**Varianty znamenají „každá vlevo odpovídá každé vpravo“.** Když to neplatí (`hello; hi` ↔ `ahoj; dobrý den`, kde `hi` ≠ `dobrý den`), je lepší vytvořit dvě slovíčka. Aplikace to nerozhodne za uživatele, ale upozorní na kolize (viz 5.1).

#### Učesání textu a porovnávání
Normalizované kopie textu se **neukládají**. Porovnává se až při dotazu, protože PostgreSQL (i při vývoji) umí `lower()` správně i pro češtinu a má rozšíření `unaccent`.

Ukládá se **jen jedna podoba textu** (`text`). Původní neučesaný vstup se neuchovává, protože rozdíl je neviditelný. Normalizovaná kopie (malá písmena, bez diakritiky) se taky neukládá, protože porovnání zvládne PostgreSQL při dotazu.

**Při uložení** servisní vrstva jen „učeše“ vstup a výsledek uloží rovnou do `text`:
1. Unicode NFC: `č` je vždy jeden znak, ne `c` + samostatný háček. To databáze sama neumí a různé klávesnice posílají různé tvary.
2. oříznout krajní mezery, vícenásobné mezery sloučit do jedné

**Při porovnávání:**

| Účel | Jak | Diakritika |
|---|---|---|
| Kontrola duplicit | v DB, bez ohledu na velikost písmen (`iexact`) | **zachovat**: `byt` ≠ `být`, `pas` ≠ `pás`, `schon` ≠ `schön` |
| Upozornění „podobné“, vyhledávání | v DB přes `unaccent` (`text__unaccent__iexact`, `__unaccent__icontains`) | ignorovat: `cau` najde `čau` |
| Striktní režim (fáze 2) | v Pythonu, jedna funkce porovná odpověď s variantami jednoho slovíčka | podle nastavení uživatele |

Poznámky:
- Rozšíření `unaccent` se zapne migrací (`UnaccentExtension` z `django.contrib.postgres`).
- Dotazy se vždy filtrují nejdřív podle uživatele a jazykového páru, takže běžný index není potřeba. Kdyby vyhledávání bylo pomalé, přidá se index nad výrazem.
- Python funkce pro striktní režim a `unaccent` v DB můžou mít v okrajových případech mírně odlišná pravidla. To je přijatelné.
- Do budoucna lze přidat rozšíření `pg_trgm`, aby upozornění „podobné“ zachytilo i překlepy (`helo` → `hello`).

### 4.6 DeckTerm

| Pole | Typ | Poznámka |
|---|---|---|
| `deck` | FK Deck | |
| `term` | FK Term | |
| `context_sentence` | text, blank | věta, ve které slovo zaznělo: „Hello, Penny.“ |
| `context_sentence_native` | text, blank | překlad věty, volitelný: „Ahoj, Penny.“ (k pochopení; na kartě v obou směrech, viz 6.4) |
| `added_at` | datetime | |

Unikátnost: `(deck, term)`.

**Věta z epizody × příkladová věta:**
- `DeckTerm.context_sentence` patří k **výskytu** (kde jsem slovo viděl). Jedno slovíčko jich může mít víc, v každém slovníku jednu.
- `Term.example_sentence` (budoucí fáze) patří k **významu** a je obecná.
- V testu má přednost věta z epizody. Když chybí, použije se příkladová věta.

### 4.7 ReviewState

| Pole | Typ | Poznámka |
|---|---|---|
| `term` | FK Term | |
| `direction` | enum | `F2N` / `N2F` |
| `due_at` | datetime, null | `null` = ještě nikdy neopakováno (nové) |
| `last_reviewed_at` | datetime, null | |
| `last_rating` | char, blank | klíč naposledy zvoleného hodnocení (`ok` / `think` / `partial` / `dontknow`) |
| `last_interval` | duration, null | naposledy použitý interval |
| `correct_streak` | int | správně za sebou |
| `lapses` | int | kolikrát celkem výsledek `wrong` (`partial` se nepočítá) |
| `reviews_count` | int | |

Unikátnost: `(term, direction)`. Oba stavy se vytvoří spolu se slovíčkem.

### 4.8 ReviewLog
Kompletní historie každé odpovědi, slouží pro statistiky a chytré intervaly.

| Pole | Typ | Poznámka |
|---|---|---|
| `user` | FK User | |
| `term` | FK Term | |
| `session` | FK StudySession, null | sezení, ve kterém odpověď padla |
| `direction` | enum | |
| `rating` | char | klíč zvoleného hodnocení (`ok` / `think` / `partial` / `dontknow`) |
| `rating_label` | char | **kopie** názvu tlačítka v okamžiku odpovědi |
| `result` | enum | **kopie** výsledku: MVP `correct` / `partial` / `wrong`; fáze 2 přidá `typo` |
| `chosen_interval` | duration | **kopie** použitého intervalu |
| `think_ms` | int, null | doba od zobrazení kartičky do otočení (ms) |
| `decide_ms` | int, null | doba od otočení do zvolení hodnocení (ms) |
| `reviewed_at` | datetime | |
| `mode` | enum | `free` / `strict` / `choice` (**fáze 2**) |
| `answer_given` | char, blank | co uživatel napsal nebo vybral (**fáze 2**) |

Pole označená fází 2 se v MVP nevytvářejí, přidají se migrací.

Hodnocení, výsledek a interval se ukládají jako **kopie**, ne jako odkaz na nastavení. Když se později tlačítka změní (jiný název, jiný čas, vlastní tlačítka), historie zůstane správná.

**Měření času (`think_ms`, `decide_ms`):**
- Měří se v prohlížeči (`performance.now()`) a posílá se spolu s hodnocením. Měření na serveru by zkreslovala rychlost sítě.
- Když uživatel během kartičky přepne aplikaci nebo zhasne telefon (událost `visibilitychange`), čas se pozastaví.
- Hodnoty nad 5 minut se uloží jako `null`, protože uživatel nejspíš odešel.
- Využití: statistiky (průměrná doba odpovědi), odhalení slovíček, která „vím“, ale dlouho přemýšlím, a později podklad pro chytré intervaly.

### 4.9 StudySession

| Pole | Typ | Poznámka |
|---|---|---|
| `user` | FK User | |
| `decks` | M2M Deck | vybrané slovníky (podslovníky se přidají automaticky) |
| `direction` | enum | `F2N` / `N2F` / `MIXED` |
| `mode` | enum | `free` / `strict` / `choice` (**fáze 2**, v MVP se nevytváří) |
| `scope` | enum | `due` (jen k opakování + nová) / `all` (vše bez ohledu na termín) |
| `max_cards` | int, null | limit karet v sezení |
| `started_at`, `finished_at` | datetime | |
| `answered`, `correct` | int | průběžné počítadlo |

Sezení si **nedrží frontu karet**, další karta se vždy vypočítá z databáze (viz 6.2). Díky tomu je stav stejný na všech zařízeních a karta odložená na 10 minut se sama vrátí, jakmile je zase na řadě.

### 4.10 Mazání

- **Odebrání slovíčka ze slovníku** smaže `DeckTerm`. Pokud slovíčko nezůstane v žádném jiném slovníku, smaže se celé, včetně historie (po potvrzení uživatelem).
- **Smazání slovníku** smaže i podslovníky (po potvrzení s počtem dotčených slovníků a slovíček). Slovíčka, která tím zůstanou bez slovníku, se smažou.

---

## 5. Přidávání slovíček

### 5.1 Ručně (fáze 1)

Formulář ve slovníku:
- **Cizí výraz**, varianty se oddělují středníkem (`hello; hi`)
- **Překlad**, varianty se oddělují středníkem (`ahoj; čau`)
- **Věta** (pole formuláře), nepovinná, uživatel ji v MVP píše sám (`She read my palm.`). Uloží se do `DeckTerm.context_sentence`. Slovo ve větě aplikace najde sama (celé slovo, kterákoliv cizí varianta, bez ohledu na velikost písmen). **Jiný tvar** slova se označí složenými závorkami: `He {ran} away.` u slovíčka `run`; prázdné `{}` znamená hlavní variantu. Závorky se nikde nezobrazují, slovo je zvýrazněné (seznam, detail, kartička) nebo nahrazené mezerou (přední strana N→F).
- Poznámka, volitelná

Formulář musí být rychlý: povinné jsou jen první dvě pole, ostatní (věta, překlad věty, poznámka) jsou schovaná pod řádkem pod tlačítkem. Ten místo „Více“ ukazuje, co v polích je: *„+ věta, poznámka“*, nebo větu s překladem (nejvýš 2 řádky) a *„upravit“*; po rozbalení *„hotovo“*. Výběr návrhu překladu doplní i větu a její překlad z daného významu ve slovníku, jen když jsou pole věty prázdná (vlastní věta se nikdy nepřepíše); náhled je pod tlačítkem, takže tlačítko neposkočí. Po uložení zůstane formulář otevřený a kurzor skočí zpět do prvního pole, aby šlo hned psát další slovíčko. Enter formulář odešle. Pole „zdroj“ (díl) není: díl určuje slovník (*Series 1 › Episode 1*), cokoliv navíc patří do poznámky.

Pole jsou označená kódem jazyka slovníku (`EN`, `CS`), aby se strany nepletly. Později se dá udělat zadávání variant jako „štítků“ (napíšeš, Enter, další).

**Kontrola duplicit (HTMX, během psaní, na obou stranách):**
Hledá se mezi slovíčky téhož uživatele a jazykového páru, a to podle **všech variant** (nejen hlavní).

1. **Shoda na cizí straně** (bez ohledu na velikost písmen, např. `hello` už existuje):
   *„Už máš v: HIMYM, Big Bang Theory (hello; hi → ahoj; čau)“*
   - **Přidat i sem:** vytvoří jen `DeckTerm` s kontextem z formuláře. Slovíčko, varianty i stav opakování zůstávají sdílené. Nové varianty z formuláře se nabídnou k připojení.
   - Pokud už slovíčko v aktuálním slovníku je, uložení se zablokuje s hláškou.
2. **Shoda jen na straně překladu** (např. píšu `hi → ahoj` a `ahoj` už je překladem `hello`):
   *„ahoj“ už máš jako překlad slova **hello** (HIMYM)*
   - **Přidat „hi“ jako variantu k hello** (doporučeno)
   - **Uložit jako samostatné slovíčko:** hodí se při jiném odstínu významu (např. `hi` = neformální), případně s poznámkou.
3. **Stejný text, jiný překlad** (např. píšu `palm → palma` a existuje `palm → dlaň`):
   *„palm“ už máš s jiným překladem: „palm → dlaň“ (HIMYM)*
   - **Stejný význam: přidat jako variantu / přidat sem**
   - **Jiný význam:** stačí slovíčko uložit, vznikne další význam. Uložení se neblokuje.
   - Blokuje se jen přesná shoda (stejné hlavní cizí slovo **i** stejný hlavní překlad).
4. **Podobné bez diakritiky** (`unaccent`, např. píšu `cau` a existuje `čau`):
   *„Podobné: čau (HIMYM)“*. Je to jen upozornění, uložení se neblokuje. Slova lišící se diakritikou můžou být opravdu různá (`byt` × `být`).

Velikost písmen se při kontrole ignoruje (`Ahoj` = `ahoj`), zobrazí se ale tak, jak je uživatel napsal.

**Přesun slovíček do jiného slovníku** (třeba omylem do `S01` místo `E01`):
- V seznamu slovíček „Vybrat“ ukáže zaškrtávátka a dole lištu: *Vše*, *Přesunout…*, *Zrušit*. Jedno slovíčko jde přesunout i z jeho detailu.
- Na další stránce se vybere cílový slovník (celá cesta, jen stejný jazykový pár) a akce **Přesunout**, nebo **Přidat i tam** (slovíčko zůstane v obou).
- Mění se jen `DeckTerm.deck`, věta, datum přidání i stav opakování zůstanou. Když slovíčko v cíli už je, nezdvojí se: v cíli se jen doplní chybějící věta a ze zdroje se odebere.

### 5.2 Vlastní slovník aplikace: návrhy překladu, další významy, IPA, příklady (hotovo)

**Hotovo:** aplikace má **vlastní slovník postavený na pojmech** (dnes asi 10 000 anglických slov a 12 500 pojmů v angličtině a češtině; obsah vytvořila AI, nic se nepřebírá z Wiktionary ani jiných slovníků, takže se zdroj neuvádí). Originál jsou soubory JSONL `dictionary/data/concepts.jsonl` (pojmy s texty podle jazyků), `words_en.jsonl` (anglická slova s odkazy na pojmy) a `lexicon_tags.json` (od 2026-10-27 jsou v gitu, na server přijdou s `git pull` a `deploy.sh` je při prázdném slovníku naimportuje: `import_lexicon --if-empty`), do databáze je nahraje příkaz `import_lexicon` (další import data nahradí). Tabulky a pravidla viz *Slovník pro více jazyků* níže a [docs/slovnik.md](slovnik.md); pásmo častosti 1–15 v mluvené řeči, úroveň CEFR a IPA mají slova, překlad (varianty `;`), poznámka a věty jsou u textů pojmů; značky (témata, styl) mají pojmy.

**Chybějící slova** (hotovo): příkaz `missing_words` vypíše anglická slova, která uživatelé přidali (cizí strana balíčků EN → …, všichni uživatelé) a ke kterým aplikace neměla nápovědu, protože je slovník nezná ani jako heslo, ani jako jiný zápis. Jedno slovo na řádek, každé jednou, abecedně; `--output soubor` je uloží do souboru. Jen čte. Podklad pro další kolo generování slovníku přes AI (tvary jako *kids*, *ran* a překlepy AI profiltruje). **Balíčky nových slov** (hotovo): příkaz `extend_lexicon` (nejdřív kontrola, pak přidá pojmy a slova, doplní texty dalších jazyků ke známým pojmům, nahradí slovo se stejným jazykem, slovem a slovním druhem), `import_lexicon` bez cesty nahraje základ + všechny balíčky podle data, pole `source` u pojmů a slov. Balíček je složka `extensions/RRRR-MM-DD/` (`concepts.jsonl`, `words_*.jsonl`, `report.txt`). Postup a pravidla pro AI: [docs/slovnik.md](slovnik.md).

**Nahlášené chyby** (hotovo 2026-10-27): v detailu slovíčka v menu ⋯ položka *Nahlásit chybu* (`vocabulary:term_report`) a v testu šedé tlačítko ⚐ vedle ✎ (`?test=<id>`, jako úprava z testu) otevře stránku se slovíčkem (varianty, věta tohoto slovníku a její překlad) a formulářem: *Co je špatně?* (*Chyba v návrhu překladu*, *Chyba v návrhu věty*, *Jiné*) a nepovinná poznámka. Po odeslání (i *Zpět*) návrat na detail, z testu na stejnou kartičku (ještě neohodnocenou), s „Díky, chyba je nahlášená.“ Model `ErrorReport` v aplikaci `dictionary`: uživatel, slovíčko (`SET_NULL`, hlášení přežije smazání), kopie slovíčka v okamžiku hlášení (kódy jazyků, cizí slovo a překlad se všemi variantami, věta a její překlad), druh, poznámka, `resolved`, data. S pojmem slovníku propojené není (import slovník nahrazuje); pojmy dohledá `dictionary.reports.matching_concepts` podle textu. Jeden uživatel má k jednomu slovíčku nejvýš jedno otevřené hlášení (podmíněný unique), další nahlášení ho přepíše. Menu i ⚐ mají vždy jen *Nahlásit chybu*; když otevřené hlášení existuje, stránka nad formulářem ukáže „✓ Nahlášeno 27. 10. Můžeš ho tady změnit.“, formulář je předvyplněný, tlačítko *Uložit změny* a potvrzení „Hlášení je upravené.“ Admin: filtr vyřízená / druh / jazyk, akce *Označit jako vyřízené*. Příkaz `reported_words` (`--output soubor`) vypíše otevřená hlášení s pojmy pro opravné kolo slovníku ([docs/slovnik.md](slovnik.md)). Slovíčka uživatelů se opravou slovníku nemění.

**Další možný krok:** tematické slovníky podle tagů (např. *Zvířata, 30 nejčastějších*), *další nejčastější slova, která ještě nemáš* podle pásem, další jazyky přes stejné rozhraní (`dictionary/providers.py`).

Původní návrh výběru významu:
Cíl: zadání slovíčka na pár písmen a jedno klepnutí.

```
EN: palm                                   [Enter]
───────────────────────────────────────────────
Vyber význam:
 1  dlaň     ruka    „She read my palm.“
 2  palma    strom   „That's a really tall palm.“
 ✓  (už máš: dlaň · HIMYM S01E01)
───────────────────────────────────────────────
 + zadat ručně
```

- Klepnutím na význam se uloží překlad i `example_sentence`.
- Jde vybrat víc významů najednou. Ovládání jde i z klávesnice (Enter, číslo významu).
- Varianta: uživatel vloží celou větu ze seriálu a klepne na slovo. Správný význam se předvybere a věta se uloží jako kontext.
- Ruční zadání zůstává vždy jako záloha.

**Zdroj dat:**
1. **Předgenerovaný slovník:** pro nejčastějších 10–20 tisíc slov daného jazyka (frekvenční seznamy z titulků: SUBTLEX, `wordfreq`) se významy, překlady a věty vygenerují předem přes LLM (Batch API). Odpověď je pak okamžitá z DB.
2. **Živý dotaz na LLM** jen u slov, která ve slovníku nejsou. Spouští se už během psaní, výsledek se uloží do sdílené cache pro všechny uživatele.
3. **Našeptávání** z předgenerovaného slovníku během psaní (`pa` → palm, paper…).

Volání LLM je schované za jednotným rozhraním, aby šel poskytovatel vyměnit.

**Orientační náklady** (odhad, ověřit pilotem na ~100 slovech):
- předgenerování 10 000 slov přes Claude Sonnet 5 v Batch API: řádově ~$20 za jazykový pár, jednorázově,
- živé dotazy přes Claude Haiku 4.5: řádově desetiny centu za slovo,
- na API klíči nastavit měsíční limit útraty.

Návrh **jen nabízí**, uložení vždy potvrzuje uživatel výběrem.

**Odložené** (dříve „Na později“, hotovo 2026-10-27): slovíčko z filmu, které uživatel nezná a návrhy ho neznají, se uloží **bez překladu** do samostatné tabulky `PendingWord` (vlastník, slovník, cizí slovo, věta, poznámka, datum), ne jako `Term`, takže nejde do testů, statistik, počtů ve stromu ani kontroly duplicit. Uložit jde jen ve formuláři slovníku, a to nabídkou v řádku návrhů *Návrhy toto slovo neznají · 📝 Odložit*, když návrhy napsané slovo neznají (HTMX `vocabulary:term_later`); ikonu v horní liště, samostatnou stránku pro rychlé uložení ani malý odkaz pod *Přidat slovíčko* uživatel nechtěl (když návrhy slovo znají, překlad si prostě vybere). Seznam `/later/` (všechny slovníky, nebo `?deck=<id>`) je malá tabulka: slovíčko (odkaz), slovník (jen u všech slovníků), uloženo a *Smazat*; poznámka malým písmem pod slovíčkem; pod tabulkou odkaz zpět (*← Zpět do slovníku „…“*, nebo *← Zpět na přehled*). **Klik na slovíčko otevře běžný formulář jeho slovníku** (`deck_detail?later=<id>`) s vyplněným slovem, větou a poznámkou, kurzorem v překladu a hned zobrazenými návrhy; skryté pole `later` řekne `term_add`, že po úspěšném přidání má `PendingWord` smazat (při chybě zůstane). Potvrzení pak nabídne odkaz *Další odložené (N)*. Ve formuláři ze seznamu se nabídka *Odložit* neukáže (slovíčko už uložené je). Jedno přidávání pro všechno: kontrola duplicit, překlad věty, varianty. Na přehledu (od 2026-10-31) nahoře malá karta (`_pending_line.html`, jen když něco čeká) ve stejném stylu jako denní cíl: velké *📝 3* a šedě *odložená čekají na překlad ›*, celá karta je odkaz na seznam; uživatel chtěl kartu zmenšit a dát ji vedle *Denního cíle* (na počítači dvě poloviny, nadpis nad obsahem; na telefonu pod sebou, každá na jeden řádek; samotná karta přes celou šířku). Větší karta (`_pending_card.html`: „N slovíček čeká na překlad: dvě nejnovější, …“ a vpravo v záhlaví *Doplnit*) je v detailu slovníku mezi *Nové slovíčko* a *Slovíčka*, jen se slovíčky toho slovníku; tam jsou ta dvě slova odkazy, které rovnou vyplní formulář (`?later=<id>`), a *Doplnit* vede na `/later/?deck=<id>`. Záhlaví formuláře má jen *+ Z tématu*. Slovo v kartě ve slovníku vyplní formulář přes HTMX (`vocabulary:term_from_later`, odpověď obnoví i kartu a seznam slovíček), stránka se znovu nenačítá. Stránka se posune jen tehdy, když sekce *Nové slovíčko* (`#new-word`) není celá vidět, a jen tak, aby byl vidět její nadpis (`app.js`, `scroll-margin-top`); totéž po otevření ze seznamu *Odložené* (`?later=`, bez kotvy). pole s cizím slovem má třídu `just-filled` a na ~2,5 s se rozsvítí fialovým okrajem, pak vybledne. Akce *Odložit*, potvrzení *Odloženo: slovo*, karta a seznam *Odložené*. Po uložení ukáže formulář stejně jako *✓ Přidáno: …* řádek *📝 Odloženo: slovo* (ikona 📝 je u akce i potvrzení zmenšená, `.later-icon`), bez počtu (ten je v kartě pod formulářem). V nabídce se při najetí podtrhne jen text, ne ikona 📝; *Smazat* v tabulce je menší a světlé, červené až při najetí. `missing_words` vypisuje i tato slovíčka, takže se dostanou do dalšího rozšíření slovníku.

**Slovíčka z tématu** (hotovo): v detailu slovníku (jen pár, pro který má slovník aplikace data: oba jazyky aspoň `MIN_TOPIC_TEXTS` = 500 textů pojmů, od 2026-11-02; jazyk jen se 17 slovy prvního slovníčku témata nemá, `topics.has_dictionary`) odkaz *+ Z tématu* → stránka `decks/<id>/words/topic/`: výběr tématu podle značek (`LexiconTag`, skupina = všechna její témata; značky stylu řeči a gramatiky nejsou témata, vulgární významy se nenabízejí) úrovní (výchozí A1–B1) a slovních druhů (podstatná jména / slovesa / přídavná jména / ostatní, výchozí všechny), nejčastější první (`band`), po 20 na stránce. Uživatel **zaškrtá**, co chce; přidají se jako jeho slovíčka (kopie, `Term.origin = dictionary`) i s větou a jejím překladem. Slovíčka se stejným významem v tomto slovníku se nenabízejí, v jiném slovníku jsou skrytá (počet a odkaz *Ukázat je*, pak šedá s názvem slovníku), aby druhý slovník téhož tématu začínal novými slovíčky. Nejvýš 20 najednou, bez „vybrat vše“. Kód `dictionary/topics.py`, anglické názvy témat `TOPIC_NAMES`.

#### Slovník pro více jazyků (hotovo 2026-10-20: struktura; další jazyky se doplňují postupně)

Aplikace má mít časem asi 5 jazyků, tedy až 20 párů (cs → es, de → cs …). **Samostatný slovník
pro každý pár se nedělá** (20 slovníků, každá oprava 20×). Slovník je postavený přes **pojmy**,
jako to dělají víceznačné slovníky (Wiktionary má překlady u anglických významů, WordNet a
BabelNet pojmy s pevným ID).

**Princip:** pojem je jeden význam nezávislý na jazyce. Významy jsou převzaté z angličtiny
(z původního en_cs: každý anglický význam = jeden pojem) a slova jazyků se na pojmy napojují.
Dva jazyky se propojí **přes pojem, ne přes anglické slovo**: anglické *palm* má dva pojmy
(dlaň, palma), takže budoucí německé *Handfläche* povede jen na českou *dlaň*, ne na *palmu*.
Tabulky jsou společné pro všechny jazyky (jazyk je sloupec), nový jazyk = nové řádky, ne nové
tabulky ani kód.

**Tabulky:**

| Tabulka | Co obsahuje |
|---|---|
| `Concept` | pojem: **stálé ID** `key` (`palm.noun.1`), značky (`LexiconTag`), `source` (`base` / balíček) |
| `ConceptText` | pojem v jednom jazyce: slova (varianty `; `, např. *kočka; kocour*), **poznámka** pro čtenáře toho jazyka (*o místě*, *hovorově*), ukázková věta se `{slovem}`; jeden pojem × jazyk = jeden řádek |
| `LexiconWord` | slovo jednoho jazyka s jedním slovním druhem: jazyk, slovo, slovní druh, četnost (`band`), úroveň, IPA, rod (kde ho jazyk má), `source` |
| `WordForm` | tvary a jiné zápisy, podle kterých se slovo najde (malými písmeny: *palms*, *mum*) |
| `ConceptTextForm` | varianty textu pojmu malými písmeny (*kočka*, *kocour*), rejstřík pro hledání ve „sloupci“ jazyka; vytváří ho import |
| `WordSense` | význam slova = vazba slovo → pojem s pořadím (nejčastější první) |

Nápověda pro pár X → Y: napsané slovo se hledá (1) jako slovo jazyka X s jeho tvary
(`WordForm` → `LexiconWord` → `WordSense`, jen jazyky se slovy, dnes en) a (2) **ve sloupci
jazyka X**: `ConceptTextForm` (každá varianta textu pojmu malými písmeny, z „kočka; kocour“
*kočka* a *kocour*; vytváří ho import, ručně se nepíše). Z nalezených pojmů se vezme `ConceptText`
v jazyce Y (překlad, poznámka, věta) + věta v jazyce X; pojem bez textu v jazyce Y se vynechá.
Pořadí a slovní druh u pojmů nalezených v textech dává anglické slovo pojmu. Stejný dotaz pro
všechny páry, takže **CS → EN funguje** a po přidání textů `es` i EN → ES, ES → CS, CS → ES.
IPA a tvary jsou u `LexiconWord` (výslovnost patří ke slovu, ne k pojmu; slova se stejným
zápisem a slovním druhem, ale jinou výslovností podle významu, *lead* olovo/vedení, zatím
nerozlišujeme: týká se desítek slov, IPA je ve výchozím stavu vypnutá a hlas prohlížeče čte podle
zápisu). Slovíčka z tématu pro libovolný pár: anglické `WordSense` pojmů s textem v obou
jazycích a se značkou tématu (úroveň, slovní druh a pořadí z anglického slova).

**Rozhodnutí:**

- **Žádné popisky pojmů.** Význam pojmu definuje jeho **anglická věta**; podle ní AI pozná,
  který význam přeložit, když přidává další jazyk.
- **Stálé ID pojmu je v souborech** (`slovo.slovní_druh.číslo`, čitelné kvůli kontrole očima i
  pro AI, bez počítadla); databáze má navíc obyčejné číselné ID. ID se nikdy nemění, věta se
  opravit smí; nový význam dostane další volné číslo.
- **Pojem nemusí mít anglické slovo** (pro významy, které anglicky jedním slovem nejdou:
  *dobírka*, *chalupa*, *tykat*): anglický text pojmu pak jen opisuje; povinná je anglická věta.
- **Poznámka patří k textu pojmu v daném jazyce**, protože ji čte uživatel v nápovědě v jeho
  jazyce. Je volitelná (asi 3 500 z 12 500 pojmů): u slov s hromadou významů (*get*, *run*),
  hovorových a vulgárních slov.
- **Texty pojmů stačí pro všechny páry**; slova jazyka (tvary, IPA, četnost) jsou doplněk.
  Další jazyk postupně: nejdřív texty pojmů (→ nápověda a témata pro všechny páry s ním), pak
  jeho slova s tvary a IPA.
- **Slovíčka uživatelů zůstávají kopie**, na slovník neodkazují; IPA, další významy a ukázková
  věta se dál hledají živě podle textu.

**Převod** (2026-10-20, jednou): každý význam původního `lexicon_en_cs.jsonl` → pojem
`slovo.druh.číslo` s texty en (slovo, věta) a cs (překlad, poznámka, věta); hesla → slova en
s tvary a odkazy na pojmy (`dictionary.lexicon_files.convert_old`). Ověřeno skriptem: návrhy,
IPA, ukázkové věty a slovíčka z tématu pro všech 9 413 tvarů jsou stejné jako před převodem.

### 5.3 Hromadně (fáze 2)
Vložení řádků ve tvaru `hello; hi - ahoj` a náhled před uložením (duplicity vyznačené).

### 5.4 Z titulků (fáze 3)
Nahrání `.srt` souboru, vypíšou se slova, která uživatel ještě nemá, i s větou, kde zazněla. Uživatel odklikne vybraná slova, překlad se navrhne a kontext se uloží automaticky.

### 5.5 Z audia (fáze 4)
Mikrofon (seriál nahlas) nebo nahraný audio soubor, přepis (Whisper), věty, dál stejně jako 5.4.

---

## 6. Testování

### 6.1 Nastavení testu

**▶︎ Procvičit jedním klikem** (od 2026-10-31): *▶︎ Procvičit* v liště a *▶︎ Procvičit slovník*
v detailu slovníku test **hned spustí**, nic se nevybírá (malé formuláře, `POST study:practice`,
ze slovníku s `deck=<id>`). Co spustí, se nastavuje na **jedné stránce ▶︎ Procvičit**
(`study:new`, dřív *Nový test* / krátce *Vlastní test*), která vypadá stejně z obou míst
a ukládá volby uživateli; tlačítka pak dělají přesně to. Uživatel nechtěl dvě místa s podobným
nastavením (sekce v Nastavení + stránka testu) ani jednorázový test.

- **Odkazy na stránku:** pod *▶︎ Procvičit slovník* drobný řádek *20 kartiček · EN ⇄ CS ·
  Nastavit* (`?deck=<id>`; počet podle voleb níže, u *jen k opakování a nová* bez limitu
  počet čekajících; když nic nečeká, navíc *nic k opakování, procvičíš si slovíčka, která ti
  nejdou*); ve slovníku bez slovíček tlačítko ani řádek nejsou. Dál *Nastavit procvičování* na konci
  testu. Pro tlačítko v liště je stránka od 2026-11-02 záložka **Nastavení › Procvičit**
  (`/settings/practice/`, dřív odkaz v záložce Test); ze slovníku (`?deck=<id>`) samostatná
  stránka bez záložek. Na přehledu pod stromem řádek pro tlačítko v liště
  není (byl tam krátce, uživatel ho měl za zbytečný: ▶︎ Procvičit v liště je univerzální).
- **Stránka:** nadpis *▶︎ Procvičit*, pod ním „Co spustí tlačítka ▶︎ Procvičit. Aplikace si to
  zapamatuje.“, karty *Slovníky*, *Směr*
  a *Které kartičky* (s limitem), dole jen *Uložit* (záložka zůstane otevřená; ze slovníku zpět
  na slovník, tam navíc *Zrušit*). Tlačítko *▶︎ Spustit test* od 2026-11-02 není: ▶︎ Procvičit
  je v liště na každé stránce a stránka je jen nastavení.
  Uživatel chtěl stejně jednoduché volby jako dřív (verze s *doporučené*, *Počet kartiček*
  a *Nejvýš nových kartiček* se mu nelíbila).
  1. **Slovníky:** ze slovníku (`?deck=<id>`, skryté pole `deck`) jen název a počet podslovníků,
     slovníky lišty se nemění. Z lišty strom = `User.practice_decks` (M2M; prázdné = všechny
     slovníky, i nově přidané; když jsou zaškrtnuté všechny kořenové, uloží se prázdné).
     Podslovníky se zahrnou automaticky.
  2. **Směr** (`User.default_direction`): `F→N`, `N→F`, oba.
  3. **Které kartičky** (`User.practice_scope`, `StudyScope`): *jen k opakování a nová* (drobně
     „když nic nečeká, doplní se slovíčka, která ti nejdou“, výběr níže) / *všechna* (každá
     karta jednou, sezení s rozsahem `all` a `max_cards` = limit).
  4. **Nejvýš kartiček** `User.practice_cards` (1–1000, výchozí 20, prázdné = bez omezení),
     pro obě volby.
  5. **Počty u voleb** v závorce: *jen k opakování a nová (42)* = na řadě + nové, *všechna
     (85)*; `services.card_counts(user, decks, direction)` (karta = `ReviewState`, tedy slovíčko
     v jednom směru; oba směry = dvakrát). Karty *Směr* a *Které kartičky* jsou šablona
     `study/_options.html`, kterou HTMX při každé změně formuláře načte znovu (`study:counts`).
- **Jen k opakování a nová** (`services.pick_practice_cards`, uloží se do
  `StudySession.picked_cards`, M2M na `ReviewState`; test pak bere jen je, rozsah `all`; odpověď
  na jinou kartu se odmítne):
  1. karty na řadě (`due_at <= now`), nejdéle čekající první,
  2. nové (náhodně),
  3. když jich je míň než limit, doplnit kartami, které přijdou nejdřív (`due_at > now` podle
     `due_at`; hlavně slovíčka, která nejdou – mají krátké intervaly); bere se 3× víc, než je
     potřeba, a z nich náhodně. Bez limitu se doplňuje jen, když nic nečeká, a to 15 karet
     (`PRACTICE_FILL_WITHOUT_LIMIT`).

  Nejvýš limit; slovíčko jen jedním směrem, druhý jen když slovíček není dost. Test tak není
  nikdy prázdný. Uživatel nechtěl čistě náhodná slovíčka (obcházela by opakování).
- Bez slovíček hláška „Zatím tu nejsou slovíčka k procvičení.“, bez slovníků stránka ▶︎ Procvičit
  s *+ Nový slovník*. V tabulce posledních testů mají testy s vybranými kartami rozsah
  *▶︎ procvičit*.
- Režim: volný (MVP); striktní a výběr z 6 přibudou ve fázi 2.
- **Názvy směrů podle jazyků** (od 2026-10-26): mají-li všechny vybrané slovníky stejný pár,
  jsou směry *EN → CS*, *CS → EN*, *EN ⇄ CS* (`StudySetupForm.name_directions`; ⇄ je SVG ikona šipky tam a pod ní zpět, filtr `arrows`);
  jinak obecně *cizí → rodný*, *rodný → cizí*, *cizí ⇄ rodný*. Stejný zápis
  s „+“ mají oba směry v tabulce posledních testů ve Statistikách (dřív „↔“).

### 6.2 Výběr další karty
1. Posbírat slovíčka ze všech `DeckTerm` vybraných slovníků a jejich podslovníků, **distinct podle Term**. Tím se duplicity mezi slovníky odfiltrují automaticky.
2. Vzít jejich `ReviewState` pro zvolené směry.
3. Pořadí:
   - Rozsah `due`: nejdřív karty s `due_at <= now`, pak nové (`due_at = null`). **Uvnitř obou skupin náhodně**: dřív šla nová slovíčka v pořadí přidání a oba směry stejného slova byly jen jednu kartu od sebe, takže druhý směr šel poznat z krátkodobé paměti. Náhoda je jen uvnitř skupin, aby při omezení „Nejvýš karet“ šla dřív slovíčka po termínu.
   - Rozsah `all`: každá karta jednou za sezení, nejdřív ty, které už byly v testu, pak nové; uvnitř skupin náhodně.
   - Náhodné pořadí je pro celý test stejné (i po obnovení stránky nebo na jiném zařízení): sezení má náhodné číslo `shuffle_seed` a karty se řadí podle `md5(seed-id karty)` přímo v databázi. Každý test má jiné číslo, tedy jiné pořadí. Kartička „vůbec nevím“ se po 10 minutách zařadí zpět na náhodné místo. Karta zodpovězená v tomto sezení se vrátí, jen když je mezitím znovu na řadě (např. „vůbec nevím“ za 10 minut).
4. Karty odložené na později (`due_at > now`) se v rozsahu `due` nevrátí, dokud nebude jejich čas.
5. Když nic nezbývá, test skončí a zobrazí se souhrn.

Při obou směrech (`MIXED`, na stránce *cizí ⇄ rodný*, u jednoho jazykového páru třeba *EN ⇄ CS*; dřív „zamíchat“) se karta vybírá napříč oběma směry. Stejné slovíčko se nemá ukázat v obou směrech hned po sobě (jen pojistka, náhodné pořadí je většinou dá daleko od sebe; přísný rozestup není potřeba, občas blízko nevadí).

**Rozestup homonym:** dva významy stejného slova (`palm` ruka / strom) se neukážou hned po sobě, aby si nenapovídaly.

**Kontext při testu z více slovníků:** když je slovíčko ve více vybraných slovnících (např. `hello` ve 20 epizodách), ukáže se jedna věta z vybraných slovníků (pokaždé jiná). Ze kterého slovníku věta je, ani v kolika slovnících slovíčko je, se na kartě neukazuje: pro učení to není důležité, je to v detailu slovíčka.

### 6.3 Hodnocení a intervaly

Po otočení kartičky se uživatel ohodnotí jedním tlačítkem. Tlačítko určuje **výsledek** (pro statistiky, `correct_streak`, `lapses`) a **interval** do dalšího opakování. Intervaly **rostou** s každým úspěšným opakováním, stejně jako v Anki nebo SuperMemo. Pevné intervaly nepoužívá žádná známá aplikace, protože buď otravují u známých slov, nebo nechají zapomenout nová.

#### Výchozí tlačítka (MVP)
Pořadí zleva doprava **od nejlepšího po nejhorší**:

| Klávesa | Emoji | Klíč | Název (legenda, čtečky) | Výsledek | Poprvé / minimum | Další opakování | Max |
|---|---|---|---|---|---|---|---|
| `1` | 😎 | `ok` | Vím | `correct` | 7 dní | předchozí × 4 | 1 rok |
| `2` | 🤔 | `think` | Vím po zamyšlení | `correct` | 3 dny | předchozí × 2,5 | 1 rok |
| `3` | 😕 | `partial` | Vzpomínám si napůl | `partial` | 1 den | pevně 1 den | |
| `4` | 😵 | `dontknow` | Vůbec nevím | `wrong` | 10 min | pevně 10 min | |

Inspirace: Anki (Again 1–10 min, Good ×2,5, Easy víc) a SuperMemo SM-2. Je to zjednodušené, bez skrytého „faktoru obtížnosti“, takže chování je předvídatelné.

#### Výpočet
```
if button has multiplier and last_interval is not null:
    interval = last_interval × multiplier
else:
    interval = button.min_interval   (or the fixed interval)
interval = clamp(interval, button.min_interval, button.max_interval)
due_at = now + interval
```
- Interval se počítá od **okamžiku odpovědi**, ne od původního termínu.
- Intervaly od 1 dne výš se **zaokrouhlují na celé dny** (půlka nahoru), např. 3 × 2,5 = 7,5 → 8 dní. Slovíčko se pak vrací zhruba ve stejnou denní dobu a čísla pod emoji jsou čitelná. Zaokrouhluje se až po použití minima a stropu.
- Po `partial` a `wrong` se do `last_interval` uloží jejich krátký pevný interval. Další úspěšná odpověď proto začne znovu od minima: růst se vynuluje.
- Výsledky a počítadla:
  - `correct`: `correct_streak += 1`
  - `partial`: `correct_streak = 0`, `lapses` se **nemění** (vzpomněl jsem si, jen ne přesně)
  - `wrong`: `correct_streak = 0`, `lapses += 1`
- Protože stav patří slovíčku, nový termín platí automaticky **ve všech slovnících**, kde slovíčko je.

#### Příklad: `ahoj → hello`
Opakuje se vždy v den, kdy je slovíčko na řadě:

| # | Datum | Tlačítko | Výpočet | Interval | Další opakování | Série | Chyby |
|---|---|---|---|---|---|---|---|
| 1 | 8. 10. 2026 | 😎 Vím | nové → minimum | 7 dní | 15. 10. 2026 | 1 | 0 |
| 2 | 15. 10. 2026 | 😎 Vím | 7 × 4 | 28 dní | 12. 11. 2026 | 2 | 0 |
| 3 | 12. 11. 2026 | 😎 Vím | 28 × 4 | 112 dní | 4. 3. 2027 | 3 | 0 |
| 4 | 4. 3. 2027 | 🤔 Po zamyšlení | 112 × 2,5 | 280 dní | 9. 12. 2027 | 4 | 0 |
| 5 | 9. 12. 2027 | 😕 Napůl | pevně | 1 den | 10. 12. 2027 | 0 | 0 |
| 6 | 10. 12. 2027 | 😎 Vím | 1 × 4 = 4 → minimum | 7 dní | 17. 12. 2027 | 1 | 0 |

Opakované „Vím“: 7 dní → 28 → 112 → 1 rok. Opakované „Po zamyšlení“: 3 dny → 8 → 20 → 50 → 125 → 313 dní → 1 rok.

#### Zobrazení tlačítek
```
┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
│   😎   │ │   🤔   │ │   😕   │ │   😵   │
│ 7 dní  │ │ 3 dny  │ │ 1 den  │ │ 10 min │
└────────┘ └────────┘ └────────┘ └────────┘
```
- Na tlačítku je **emoji** (univerzální pro všechny jazyky) a pod ním **skutečný příští interval pro tuto kartičku**, ne obecné pravidlo. U kartičky s intervalem 112 dní by bylo `1 rok · 280 dní · 1 den · 10 min`.
- Čas se formátuje podle jazyka UI (`10 min`, `3 dny`, `1 rok`).
- Jen starší emoji (Unicode 6–8), aby se správně zobrazila i na starších zařízeních.
- **Barva pozadí** jako doplněk: zelená, světle zelená, oranžová, červená (jemné odstíny). Barva nikdy není jediný rozlišovací znak, takže to nevadí barvoslepým.
- Na mobilu jedna řada 4 tlačítek (případně mřížka 2×2 na úzkých displejích).
- **Nápověda jako okno** (od 2026-10-26): *Jak test funguje* je `<dialog>` přes kartičku: jedna věta o principu (čím hůř, tím dřív slovíčko přijde znovu) a čtyři smajlíci s názvem. Ostatní tlačítka mají text nebo známou ikonu, klávesy jsou na tlačítkách a v nápovědě. Při prvním testu se otevře samo, dokud ho uživatel jednou nezavře (*Rozumím* nebo Esc → `POST study:help_seen` → `User.seen_test_help`, platí pro účet na všech zařízeních). Pak jen přes **„?“** pod kartičkou. Dokud je okno otevřené, klávesy testu nefungují a čas otevřeného okna se nepočítá do doby přemýšlení.
- Na počítači i **tooltip** s názvem při najetí myší. Na mobilu tooltip nefunguje, tam slouží legenda.
- **Interval pod tlačítky** (*10 min*, *7 dní*) jen se zapnutou volbou Nastavení › Kartička › *Ukazovat, kdy slovíčko přijde znovu* (`User.show_intervals`, výchozí vypnuto): čísla se mění a odvádějí pozornost, rozhoduje se podle toho, jak slovíčko uměl.
- **`aria-label`** pro čtečky obrazovky, např. „Vím, opakovat za 7 dní“ (bez intervalu jen „Vím“).

#### Ovládání z klávesnice (počítač)
- **mezerník** otočí kartičku,
- **`1`–`4`** vyberou hodnocení. Malá nápověda s číslem je na tlačítku, jen na počítači.
- **`E`** (nebo ✎ vedle **?** pod kartičkou) otevře úpravu slovíčka (`term_edit` s `?test=<id>`); tlačítka *Uložit a zpět do testu* / *Neukládat a zpět do testu* vrací do testu na stejnou kartičku (ještě nebyla ohodnocená). Během testu se ve formuláři neukazuje *Odebrat z tohoto slovníku*.

#### Návrh pro snadné budoucí úpravy
- V MVP jsou tlačítka **konstanta v kódu** (`study/ratings.py`): klíč, emoji, název, výsledek, minimum, násobek (nebo žádný = pevný interval), maximum a klávesa. V MVP se pro ně nedělá tabulka ani obrazovka nastavení.
- Celý výpočet je v **jedné funkci** servisní vrstvy (stav opakování + hodnocení → nový stav). Jakákoliv změna logiky mění jen tuhle funkci.
- Šablona vykresluje tlačítka ze seznamu, ne napevno.
- `ReviewLog` ukládá kopie (viz 4.8), takže změna tlačítek nerozbije historii.

#### Budoucí rozšíření
- **Vlastní tlačítka uživatele:** tabulka `RatingButton` (user, key, emoji, label, result, min, multiplier, max, position), naplněná výchozí sadou. Funkce pro výpočet bude číst z ní. Počet tlačítek 2–6 kvůli mobilu.
- **Pořadí tlačítek** (nejlepší vlevo nebo vpravo) v nastavení.
- **Mírnější „napůl“:** např. další „Vím“ naváže na čtvrtinu intervalu před chybou místo minima. Rozhodne se podle zkušenosti z MVP.
- **Chytrý návrh** (SM-2 / FSRS, využije i `think_ms`): jedno tlačítko se zvýrazní jako doporučené.

### 6.4 Volný režim (MVP)
Základní kartičkový test: uvidím slovíčko, zamyslím se, otočím kartičku a podle toho, jak dobře jsem ho věděl, zvolím, kdy se má znovu objevit.

1. **Na každé straně jedno velké slovíčko a pod ním jedna věta ve stejném jazyce** se zvýrazněným slovem (uživatel chtěl soustředění: dřív bylo po otočení vidět 3 věty a 2 slovíčka). F→N: vpředu *palm* + anglická věta, vzadu *dlaň* + překlad věty. N→F: vpředu *dlaň* + překlad věty („Umí číst z **dlaně**.“), vzadu *palm* + anglická věta. Bez překladu věty: N→F vpředu anglická věta **s mezerou místo slova** (cloze), vzadu doplněná; F→N vzadu znovu anglická věta. Když slovo ve větě nejde najít (jiný tvar bez označení), N→F má větu jen vzadu. Uživatel se hodnotí podle slovíčka, ne podle celé věty.
2. Tlačítko „Ukázat“ kartičku **otočí**: přední strana zmizí a na jejím místě je zadní (study.js), bez čáry a bez opakování věty. Pod větou drobně a šedě (`.card-extra`) vlastní další významy, „… je i“, poznámka a významy ze slovníku (viz 6.4 Homonyma), jen když jsou. IPA u F→N je vidět hned vpředu (zadní strana už cizí slovo nemá).
3. Uživatel se ohodnotí jedním z tlačítek (6.3).

**Výslovnost** (hotovo): u cizího slova (ve směru F→N hned, protože slovo je otázka a zvuk nic neprozradí; ve směru N→F po otočení karty) a v detailu slovíčka: šedé, lehce průhledné 🔊 (ve směru F→N na řádku otázky, ve směru N→F na řádku odpovědi, vždy u **pravého okraje kartičky** a svisle na středu řádku, aby ho palec našel vždy na stejném místě a slovo neposkakovalo; slovo zůstává uprostřed, po obou stranách je místo na ikonu, slova delší než 10 znaků mají menší písmo; v detailu slovíčka vedle nadpisu; při najetí, klepnutí a přehrávání ztmavne) a pod slovem menším šedým písmem IPA v hranatých závorkách (`[pɑːm]`), ale **jen když si ho uživatel zapne** (`User.show_ipa`, výchozí vypnuto: většina lidí IPA neumí číst). Závorky ze zdroje (`[…]` i `/…/`) se při čtení odstraní a šablona přidá jednotné `[…]`. IPA je ze slovníku aplikace (`LexiconWord.ipa`). Mp3 se přehrává přímo z Wikimedia Commons až po kliknutí nebo klávese **P**, nic se neukládá. Hledá se hlavní cizí varianta, bez ohledu na velikost písmen; při víc slovních druzích se bere IPA nejčastějšího hesla. Bez dat se řádek neukáže. 🔊 je vždycky (volba „Ukazovat výslovnost“ byla zrušena). Nastavení › Kartička: *Přehrát automaticky* (zapnuto; F→N hned, jak se kartička ukáže, N→F po kliknutí na Ukázat) s volbou *slovo* / *celé použití ve větě* (bez věty slovo). Prohlížeče nedovolí mluvit před prvním kliknutím na stránce, takže úplně první kartička testu se sama nepřečte (načtení testu bez nové stránky by to vyřešilo, ale zatím to není potřeba). Zdroje jsou za rozhraním `get_pronunciation(word, foreign_code)` v `dictionary/providers.py` s pořadím ve `VOCABOO_PRONUNCIATION_PROVIDERS`; **Zvuk dělá hlas prohlížeče** (hotovo, Web Speech API, zdarma a bez serveru; nahrávky z Wikimedia Commons byly odstraněny spolu s Wiktionary): slovo (hlavní cizí varianta) i větu na kartičce (🔊 na konci věty, klávesa **V**; ve směru N→F až po otočení) a věty v detailu slovíčka. Jazyk podle slovníku, u angličtiny přednost americkému hlasu (v seriálech nejčastější) a hlasům typu Google / Microsoft Natural; čte o něco pomaleji (0,9). Tlačítko přijde schované a JS ho ukáže, když prohlížeč umí mluvit vůbec. Hlas se vybírá až při přehrání; když prohlížeč pro jazyk hlas nenahlásí (některé je hlásí pozdě nebo s jiným kódem), předá se jen jazyk a prohlížeč vybere sám. Kvalita podle zařízení: Android, Windows, Mac a Chrome na Linuxu dobře, Firefox na Linuxu roboticky nebo bez hlasu. Hlas na serveru (Piper, cloud) jde přidat později jako další zdroj, kdyby hlasy prohlížeče nestačily.

**Zobrazení variant** (slovíčko `hello; hi` ↔ `ahoj; čau`):

| Směr | Přední strana | Zadní strana |
|---|---|---|
| EN → CS | **hello** *(také: hi)* | ahoj · čau |
| CS → EN | **ahoj** *(také: čau)* | hello · hi |

- Přední strana: hlavní varianta velkým písmem, ostatní menším. Synonyma zpřesňují význam otázky.
- Zadní strana: všechny varianty druhé strany.

Varianty jsou rovnocenné: uživatel se hodnotí sám, takže když si řekne „hi“ a na zadní straně je `hello · hi`, ví to.

**Homonyma ve směru F→N** (`palm` má dva významy, otázka by byla nejednoznačná):
1. **Věta jako nápověda:** na přední straně se ukáže kontextová věta se zvýrazněným slovem: *„She read my **palm**.“* Ve směru F→N věta nic neprozradí, naopak určí význam.
2. **Bez věty:** na přední straně se ukáže počet významů: **palm** *(2 významy)*. Počítají se vlastní slovíčka se stejným cizím slovem.
3. **Zadní strana učí i ostatní významy**, seřazeno od nejdůležitějšího:
   ```
   dlaň                                   ← odpověď
   Učíš se i: palm → palma                ← vlastní slovíčka se stejným cizím slovem (zřídka)
   „She can read from her palm.“          ← věta
   pracka · lehký · světlý +3             ← slovník aplikace, menší a šedé
   ```
   Ve směru F→N je u vlastních jen překlad (*Učíš se i: palma*). Ze slovníku se ukazuje z každého významu jen **první varianta**, aby šly významy oddělit tečkou (`moment · přídavek · druhý`, ne `moment; okamžik · přídavek; nášup`). Načte se při otočení karty, nic se neukládá. Stejný seznam je v detailu slovíčka a u významu ze slovníku je tlačítko **„+ Učit se i tento význam“**, které založí nové slovíčko ve stejném slovníku. Na kartě jsou vlastní významy vždy všechny, ze slovníku **tolik, kolik se vejde na jeden řádek**, a *„+N“*, které zbytek rozbalí na místě (dlouhý seznam by na mobilu odsunul odpověď). Měří to prohlížeč po otočení karty i po otočení telefonu; tečka mezi slovy zůstává u předchozího slova, takže řádek nikdy nezačíná tečkou.; v detailu slovíčka všechny i se všemi variantami. Významy ze slovníku na kartě jde vypnout v Nastavení (`User.show_other_meanings`, výchozí zapnuto).

Ve směru N→F homonyma nevadí: `dlaň → palm` a `palma → palm` jsou dvě jednoznačné otázky.

**Kolize překladu:** když má víc slovíček stejnou variantu na straně otázky (např. dvě slovíčka s překladem `ahoj`):
- na zadní straně se ukáže upozornění: *„ahoj“ je i: hello*.

### 6.5 Striktní režim (fáze 2)
1. Zobrazí se výraz a pod ním textové pole.
2. Po odeslání se odpověď porovná se **všemi variantami** druhé strany. Kterákoliv varianta je správně a po správné odpovědi se ukážou ostatní (*„Správně! Také: hello“*). Při kolizi překladu se přijme i varianta jiného slovíčka se stejnou otázkou, s hláškou *„Správně, ale tady je myšleno: hi (neformálně)“*. Porovnání:
   - podle nastavení se ignorují velká a malá písmena a diakritika,
   - vždy se oříznou krajní mezery a sloučí vícenásobné,
   - při zapnuté toleranci překlepu: Levenshteinova vzdálenost ≤ 1, a to jen pro slova delší než 3 znaky.
3. Výsledek:
   - **correct:** zobrazí se odpověď a uživatel volí interval,
   - **typo:** zobrazí se „Skoro – správně je *hello*“ a uživatel volí interval,
   - **wrong:** zobrazí se správná odpověď a předvybere se „Vůbec nevím“. Uživatel může přepsat, např. když jen napsal synonymum, které chybí ve variantách.
4. U výsledku `wrong` je odkaz „Přidat mou odpověď jako variantu“.

### 6.6 Výběr z 6 (fáze 2)
1. Zobrazí se výraz a 6 možností (1 správná + 5 špatných).
2. Špatné možnosti se berou přednostně ze stejných slovníků, jinak z ostatních slovíček uživatele se stejným jazykovým párem. Nesmí to být varianty správné odpovědi.
3. Když nejsou dostupné aspoň 4 možnosti celkem, režim se pro danou kartu přepne na volný.
4. Správně: uživatel volí interval. Špatně: zvýrazní se správná odpověď a předvybere se „Vůbec nevím“.

### 6.7 Souhrn sezení
Počet karet, úspěšnost, seznam chybných slovíček a tlačítko „Procvičit chybné znovu“ (rozsah `all` nad chybnými).

**„Tohle slovíčko ti nejde“** (hotovo): jedno slovíčko z testu, které **dlouhodobě** padá a ještě nemá větu, s formulářem na větu. Cíl: místo dalšího seznamu jedna konkrétní akce na pár vteřin, protože ve větě se slovíčko učí líp.
- Výběr se počítá z `ReviewLog` (nic se neukládá navíc; `result` je kopie, takže to funguje i po změně tlačítek): posledních 8 odpovědí slovíčka (oba směry, `ROW_NUMBER() OVER (PARTITION BY term ORDER BY reviewed_at DESC)`), aspoň 3 odpovědi, podíl chyb aspoň 50 % (`wrong` = 1, `partial` = 0,5). Nejhorší první, při shodě to, co padlo víckrát. Slovíčka, která větu už mají (v některém slovníku testu), se přeskočí. `ReviewState.lapses` se nepoužívá: roste napořád a naučené slovo by z výběru nikdy nevypadlo. Konstanty `HARD_WORD_*` v `study/services.py`.
- Nad formulářem barevné tečky posledních odpovědí pro každý směr (`EN → CS`, `CS → EN`, kódy jazyků se vejdou na mobil), od nejstarší: posledních 8 (`DOTS_SHOWN`), starší za „+N“ s titulkem „12 starších: 8× 😵 · 4× 😎“, klik rozbalí až 30 (`DOTS_MAX`) a při víc odpovědích odkaz „celá historie“ do detailu slovíčka. Místo pro „+N“ je v obou řádcích, aby tečky začínaly pod sebou.
- Formulář: věta pod cizím slovem (s 🔊), překlad věty pod českým; na počítači vedle sebe, na mobilu pod sebou. Věta je povinná, překlad ne. Uloží se do `DeckTerm` slovníku, odkud test slovíčko vzal (při víc slovnících do nejdřív přidaného). HTMX, bez obnovení stránky; pak „✓ Uloženo“. „Teď ne“ formulář jen schová (po dalším testu se slovíčko může nabídnout znovu, jemné připomenutí).
- Příklad ze slovníku aplikace: věta (a její překlad) **významu**, jehož překlad sedí na překlad slovíčka (u `palm → dlaň` ne věta o palmě). „Použít“ vyplní obě pole i se značkami `{…}`; v textu nabídky se značky neukazují.

**Překlad věty na kartě:** N→F vpředu místo anglické věty, F→N na zadní straně; stejně velký a stejně barevný jako anglická věta, bez kurzívy. Slovo v překladu se zvýrazní, když ho aplikace najde (stejný tvar jako překlad) nebo je ve složených závorkách.

---

## 7. Statistiky

Všechny statistiky se počítají z `ReviewLog` a `ReviewState`. Datový model se pro ně nemění, přibude jen index na `ReviewLog (user, term, reviewed_at)`. Počítají se dotazem nad historií. Kdyby to bylo pomalé, přidá se denní souhrnná tabulka.

### 7.1 Detail slovíčka
Odpovídá na otázku „zlepšuju se?“. Pořadí na stránce (od 2026-10-26): slovo s výslovností [IPA]
na jednom řádku (menší, šedá; jen se zapnutou IPA), překlad, řádek tlačítek stejné výšky
(*🔊 Přehrát*, *✎ Upravit*, menu *⋯* s *Přesunout* a *Odebrat ze slovníku*; vedle slova nic,
aby se dlouhá fráze na telefonu mohla zalomit), poznámka,
v záhlaví karty *Opakování* vpravo (obyčejný text s barevnou tečkou, aby nevypadal jako tlačítko; titulek vysvětluje pravidlo „umíš“) (**stav** *Umíš* / *Učíš se* / *Nové* podle `services.term_status`, stejné pravidlo
jako ve Statistikách: umíš = každý směr, ve kterém bylo v testu, aspoň `KNOWN_STREAK` správně za
sebou (`stats.is_known`; netestovaný směr se nepočítá), nové = ještě v testu
nebylo; *N× v testu* (odpovědi obou směrů dohromady) a pravidlo „umíš“ jen v titulku stavu), **Opakování**, *Ve slovnících*, *Další významy*, sbalená *Historie odpovědí*.

**Opakování**: pro každý směr řádek pod sebou (směry podle jazyků, *EN → CS* / *CS → EN*):
- *Další opakování: za 3 dny* (`due_text`); přesné datum a „správně za sebou“ jen v titulku.
  Slovíčko bez odpovědi v tom směru: *Nové, ještě nebylo v testu*, bez grafu.
- **grafy odpovědí** (`study.services.answer_charts`, šablona `vocabulary/_answer_chart.html`,
  SVG bez knihovny): pro každý směr jeden graf posledních nejvýš 30 odpovědí, na svislé ose 4
  úrovně se smajlíky (18 px, řádky 24 px), dole 😵, nahoře 😎; bod v barvě hodnocení
  s titulkem (datum, čas, hodnocení), body spojené čarou od 2 odpovědí. **Společná časová
  osa** obou směrů (spočítaná z odpovědí obou dohromady, stejný den je pod sebou): odpovědi
  téhož dne vedle sebe (krok 1, nic se nepřekrývá), mezera pár dní krok
  1,4 + 0,5·log₂(1 + dny), mezera od 7 dní je zkrácená na 6 kroků a čára přes ni přerušovaná
  (bez popisku a bez přerušení osy). Pod každým grafem data jeho první a poslední odpovědi
  (jen poslední, když jsou ve stejný den nebo blíž než 25 % šířky). Graf končí poslední odpovědí. Pevná výška, vodorovně přes celou šířku (pozice
  v procentech, smajlíky osy ve vlastním úzkém sloupci).

**Historie odpovědí** (`<details>`, sbalená): kdy, směr (*EN → CS*), hodnocení jako smajlík
(název v titulku), doba přemýšlení (`think_ms`). Sloupec s intervalem byl odstraněn.

- (fáze 2) **trend doby přemýšlení**, např. 6,1 s → 1,2 s. Ukáže zlepšení, i když hodnocení zůstává „OK“.

### 7.2 Statistiky slovníku (fáze 2)
```
HIMYM              slovíček   😎 vím   🤔 zamyšlení   😕 napůl   😵 nevím   nové
├── S01E01           42        70 %       15 %          10 %        5 %       0
├── S01E02           35        35 %       25 %          15 %       15 %      10 %
└── S01E03           28         —          —             —           —      100 %
```
- Stav slovíčka = jeho **poslední hodnocení** (pro zvolený směr, nebo horší z obou).
- Nadřazené uzly (S01, HIMYM) se sečtou z podslovníků, každé slovíčko se ale počítá jen jednou.
- Statistika slovníku říká, **jak znáš jeho slovíčka**, bez ohledu na to, z jakého testu odpověď přišla. Slovíčko je sdílené, takže `hello` zkoušené přes BBT se projeví i v HIMYM. Pokud by bylo potřeba rozlišit „výsledky testů spuštěných z tohoto slovníku“, jde to přes `StudySession.decks`.

### 7.3 Celkový přehled (hotovo: stránka Statistiky)
Stránka `/stats/` (odkaz v liště, na telefonu ikona 📊; od 2026-11-02 pod dlaždicemi záložky *Slovíčka* `/stats/` s oběma grafy, *Testy* `/stats/tests/` a *Co ti nejde* `/stats/hard/`), počítá se při zobrazení z `Term` a `ReviewLog` (`study/stats.py`), nic se neukládá: dlaždice (slovíček celkem a tento týden, umíš / učíš se / nová – **umíš** = každý testovaný směr aspoň `KNOWN_STREAK` (2) správně za sebou, jedno pravidlo `stats.is_known` pro dlaždice, *naučeno* na přehledu i detail slovíčka (od 2026-10-26; dřív jen směr F→N), 🔥 dní v řadě a nejdelší série – od 2026-11-03 se den počítá, když splní denní cíl (minuty jako u cíle, podle dnešního nastavení cíle i pro staré dny), bez cíle stačí aspoň jedna odpověď; `stats._streak`, odpovědí), čárový graf *Slovíčka* (od 2026-11-17 jediný graf záložky, tři čáry ve stejném měřítku, `stats._words_chart` + `_known_counts`: fialově slovíček celkem od prvního slovíčka, zeleně kolik slovíček v daném bodě splňovalo `is_known`, červeně kolik bylo zapomenutých = chyba (😕 nebo 😵) ve směru, který už měl `KNOWN_STREAK` správně za sebou, a do té chvíle znovu neumíš (od 2026-12-08, `stats._replay`; dřív „aspoň jednou umíš, ale v tu chvíli ne“, takže první test druhého směru u slovíčka umíš jedním směrem falešně přidal zapomenuté – teď slovíčko jen přestane být umíš; stejné pravidlo jako 🐿️ zapomínáš); zelená a červená jen když existuje aspoň jedna odpověď, jsou to stavy dopočítané z historie odpovědí do konce bodu, poslední bod umíš = dlaždice *umíš*; kreslí se v pořadí fialová, červená, zelená (umíš navrchu); titulek každé tečky má všechna tři čísla; kroky: do 14 dní po dnech, do 4 měsíců po týdnech, do 2 let po měsících, pak po čtvrtletích; osa Y s 5 kulatými hodnotami, nejvýš 5 popisků data; nad grafem legenda s dnešními čísly a ⓘ s vysvětlením čar a pravidlem umíš, pod grafem drobně „po týdnech od …“ (dřív nad grafem i s pravidlem, uživateli to přišlo dlouhé a nevzhledné). Uživatel chtěl vidět, jak to vypadá v čase, např. po měsíci 85 naučených a 15 zapomenutých, a nakonec vše v jednom grafu. Cestou zkoušené a zamítnuté: samostatný graf *Umíš*, druhá přerušovaná čára *naučená aspoň jednou*, graf týdenních přírůstků naučeno/zapomenuto (zrcadlo, sloupce, plochy, bilance) – ukazoval pohyb, ne stav; skládaná plocha – horní číslo by se muselo odečítat; osa zůstává po týdnech – míchat týdny s posledními dny by zkreslovalo sklon; uživatel nechtěl ani jeden graf s vrstvami umíš / učíš se / nová, působil demotivačně), tabulka *Poslední testy* (10 posledních testů s aspoň jednou odpovědí, počítáno z odpovědí, ne z počítadel testu: datum a čas, poslední 3 úrovně cesty slovníku s „…“ na začátku u delší cesty (celá cesta v titulku), směr „EN → CS“ / „CS → EN“ / „EN ⇄ CS“, rozsah a limit, počet slovíček – při ⇄ každé dvakrát, úspěšnost procentem a krátkým jednobarevným ukazatelem (počty 😎 🤔 😕 😵 v titulku), délka (⏹ u nedokončeného); nad ní počet testů za 14 dní a průměr slovíček; klik otevře souhrn testu; na telefonu blok) a sekce *Co ti nejde* (vždy za posledních 30 dní (bez přepínače); slovíčko „nejde“, když mělo v období 😵 nebo 😕 a v některém směru nemá 2 správné po sobě; až 8 otočných kartiček jako v testu v pořadí `STATS_FACTS`: vpředu uprostřed jen jedna strana slovíčka na barevném podkladu druhu (název druhu jen pro čtečky; zvířátko i název uživateli přebíraly pozornost od slovíčka, barva stačí), vzadu pod slovíčkem malé zvířátko s řádkem „název (hodnota)“ (střídavě cizí / rodná, u 🦀 ten těžký směr), po klepnutí vzadu druhá strana, drobně důvod a odkaz *Detail*, odkaz na detail, slovíčko se neopakuje; vzadu jeden drobný řádek „název (hodnota)“; 8 druhů s krátkými přirozenými názvy (uživatel chtěl jednoduché a krátké, 🐘 pořád dokola a 🦎 pleteš si vyřazeny, byly nejasné nebo stejné jako jiné): 🦈 nejčastěji nevíš (3×), 🦀 jen jedním směrem, 🐢 dlouho přemýšlíš (9 s, celé sekundy), 🐇 rychle a vedle (1,2 s; 😵 pod 3 s), 🐿️ zapomínáš (2×; chyba po 2 správných za sebou), 🐒 střídavě víš a nevíš (4×; aspoň 3 změny), 🐌 učíš se nejdéle (45 dní), 🦒 nejdelší, co ti nejde). **Denní cíl** (od 2026-10-31): `User.daily_goal` (minuty, 1–600, výchozí 15, prázdné = bez cíle) v Nastavení › Cíle › *Denní cíl (min)* (do 2026-11-02 v záložce Test); nahoře na přehledu malá karta jako čísla v *Dnes*: velké *⏱️ 12 / 15 min* a pod ním šedě *denní cíl ›* (celá karta je odkaz na Nastavení › Cíle) (na telefonu vedle; pruh a nadpis uživatel nakonec nechtěl, varianta U3) (minuty = `stats.goal_minutes`: součet `think_ms + decide_ms` dnešních odpovědí, u jedné odpovědi nejvýš 20 s (`GOAL_CARD_LIMIT_MS`), bez času 0; aby se cíl nesplnil sám otevřeným a opuštěným testem; jen pro cíl, ⏱️ čas v testech i délka testu ve Statistikách zůstávají jako délka testu); po splnění zeleně *✓ 16 / 15 min*. Bez cíle se karta neukazuje. **Série** (od 2026-11-03): vedle cíle malá karta *🔥 5 · dní v řadě ›* (`study/_streak_card.html`, `stats.day_streak`, odkaz na Statistiky), počítá stejně jako dlaždice ve Statistikách; série platí, i když byl poslední započítaný den včera – dokud dnešek nepočítá, je plamínek šedý a za textem *· dnes ještě ne* (uživatel to chtěl jako motivaci nepřerušit sérii); karta je tam i při 0 (šedý plamínek, *0 dní v řadě · dnes ještě ne*), jakmile má účet aspoň jednu odpověď, aby uživatel věděl, že sérii může začít (uživatel 2026-11-03); před prvním testem se neukazuje. Na počítači tři karty vedle sebe, na telefonu pod sebou. Bez tlačítka ▶︎ Procvičit (to je v liště). Na přehledu nad slovníky je *Dnes*, jen pozitivní čísla testů: 🎯 poprvé správně (dnes poprvé v historii 😎 nebo 🤔, kterýkoli směr), 🎓 naučeno (poprvé 2× po sobě správně cizí → rodný), 📚 různých slovíček v testech, ⏱️ čas v testech; každé číslo je přepínač, pod čísly sloupcový graf vybraného čísla za 7 dní (hodnota nad sloupcem, ostatní dny světle modře, dnešek modře). Pod *Dnes* je od 2026-12-08 karta *Posledních 7 dní učení* (`study/_recent_days.html`, `stats.recent_days`): posledních 7 aktivních dní (den s odpovědí nebo přidaným slovíčkem, ostatní se přeskočí – uživatele nezajímá, co bylo před měsícem, ale poslední dny, kdy byl aktivní), u každého dne nahoru sytě indigově *umíš +* (slovíčka, která ten den začala splňovat `is_known`, i znovu naučená – proto jiný název než 🎓 naučeno, které počítá jen poprvé), dolů světle indigově *zapomenuto −* (stejné pravidlo jako červená čára ve Statistikách), nad dnem malé šedé *+N přidáno*; nahoru i dolů jedno měřítko (výška části podle nejvyššího dne), nahoře legenda „▪ umíš +12 · ▪ zapomenuto −6 · přidáno +23“ (čtverečky v barvách sloupců, přidáno bez čtverečku – šedý zkoušel uživatel a nechtěl, jako legenda ve Statistikách; celý souhrn zůstává jako popis grafu pro čtečky) a ⓘ; bez aktivního dne se karta neukazuje. Když za těch 7 dní není žádné umíš + ani zapomenuto − (jen přidaná slovíčka nebo odpovědi bez změny), je místo prázdného grafu věta „V těchto dnech nepřibylo žádné „umíš“ ani zapomenuté slovíčko. Přidaná slovíčka: 21.“ (uživatel na lokálních datech viděl jen čísla bez sloupců; čekat na 7 aktivních dní jsme zamítli – nevyřešilo by to a nový uživatel by kartu dlouho neviděl). Uživatel vybíral z návrhů: tři sloupce vedle sebe, přepínač jako *Dnes*, čárový graf jako ve Statistikách (za 7 dní skoro rovné čáry) a zrcadlový graf; vybral zrcadlový v jedné barvě aplikace (zelená/červená mu přišla příliš barevná). Čárový graf ve Statistikách zůstal beze změny. Na přehledu byla do 2026-11-03 karta *Co ti nešlo* (3 kartičky z posledního dne s testem); uživatel ji odstranil, protože zabírala hodně místa a nedalo se s ní nic dělat, a slovíčka, která nešla, test stejně vrací sám (😵 za 10 minut, 😕 zítra). Kartičky jsou jen ve Statistikách. Graf je čisté SVG bez knihovny (popisky a tečky jsou HTML, aby se na telefonu nedeformovaly); souřadnice se posílají jako text, protože česká lokalizace šablon by psala desetinnou čárku. Původní seznam:
- počet zopakování za den a týden,
- úspěšnost v čase (podíl hodnocení OK po týdnech),
- série dní v řadě,
- počet přidaných slovíček v čase,
- rozložení slovíček podle stavu (nová / učím se / umím).

### 7.4 Problémová slovíčka (fáze 2)
- **často zapomínaná:** vysoké `lapses`,
- **zhoršující se:** dřív OK, teď „vůbec nevím“,
- **pomalá:** hodnocení OK, ale dlouhé `think_ms`,
- tlačítko „Procvičit tato slovíčka“ spustí test nad výběrem.

---

## 8. Obrazovky

| Obrazovka | Obsah |
|---|---|
| Šipky | jazykový pár a překlad (EN → CS, palm → dlaň) kreslí malá SVG šipka na středu velkých písmen (tenká čára jako ostatní ikony): `{% arrow %}` / `{% arrow both=True %}` a filtr `|arrows` z `vocabulary/templatetags/arrows.py`; v čistém textu (title, select, název stránky) zůstává znak → |
| Jazyk aplikace | `LANGUAGES` = čeština, angličtina, španělština (evropská, tykání; od 2026-10-20), ukrajinština (od 2026-11-02; tykání *ти*, genderově neutrální formulace, 4 tvary množného čísla; překlad strojový, před spuštěním ho má projít rodilý mluvčí; termíny: словник, слова, Тренувати, картка, Огляд, Налаштування, Довідка); od 2026-11-02 také němčina, francouzština, italština, polština a ruština, celé rozhraní i nápověda, strojově, tykání, genderově neutrálně; slovník = Wörterbuch / dictionnaire / dizionario / słowniczek / словарь; ruské ▶︎ Procvičit = «Учить», aby se pět záložek Nastavení vešlo na telefon; přepínač pod přihlášením se na telefonu zalomí); `LocaleMiddleware` (cookie přepínače, jinak prohlížeč), přihlášený: `User.ui_language` (prázdné = podle prohlížeče, stávající uživatelé `cs`) přes `accounts.middleware.UserLanguageMiddleware`; Nastavení › Aplikace › Jazyk aplikace (uloží i cookie); na přihlášení přepínač *Čeština · English* (`set_language`); zdrojové texty v kódu anglicky, čeština je překlad v `locale/cs/LC_MESSAGES/django.po` (+ zkompilované `.mo` v gitu, test `tests/test_translations.py` hlídá úplnost); výchozí jazyk pro neznámý jazyk prohlížeče je angličtina; texty v JS přes `gettext()` z `/jsi18n/` (`djangojs.po`); názvy jazyků podle stránky (`Language.label`, `LANGUAGE_NAMES`); formáty dat podle jazyka v `config/formats/<kód>/formats.py`; nápověda: jedna šablona na jazyk `templates/help/<jazyk>/<záložka>.html` (všech 9 jazyků), bez překladu se ukáže anglická |
| Aplikace na ploše (PWA) | `static/manifest.webmanifest` (`id`/`scope`/`start_url` `/`, `standalone`, ikony 192 a 512 zvlášť `any` a `maskable`; duch je v bezpečné střední části); v `base.html` `theme-color` (světlý indigo `#5b4bc4`, tmavý `#13171f`, při volbě vzhledu v menu ho přepne `app.js`), značky pro iOS (`apple-mobile-web-app-*`) a `viewport-fit=cover` s okraji `env(safe-area-inset-*)` v `app.css`. **Instalace** (`app.js`): Android / Chrome / Edge pošlou `beforeinstallprompt`, aplikace ho podrží a tlačítko **Nainstalovat** (kartička na přehledu a nabídka *Dej si Vocaboo na plochu* v Nastavení › Aplikace, s ikonou `_ghost_install.html`) otevře okno prohlížeče; iPhone/iPad (bez té události) dostane dialog `#install-guide-ios` s postupem *Sdílet → Přidat na plochu → Přidat*, Android bez té události (Firefox a podobné, nebo Chrome, který instalaci ještě nenabídl) dialog `#install-guide-android` s postupem z menu prohlížeče *⋮ → Instalovat aplikaci / Přidat na plochu → potvrdit*; systém podle `navigator.userAgent`. Nabídka v Nastavení je jen tam, kde instalace jde a aplikace ještě neběží z plochy (`display-mode: standalone` / `navigator.standalone`). Na přehledu na dotykovém zařízení (`pointer: coarse`) jednou kartička *Dej si Vocaboo na plochu* (*Nainstalovat* / *Teď ne*); po *Teď ne*, po instalaci nebo po otevření postupu (iPhone, Android bez okna) se už neukáže (`localStorage` `vocaboo.installDismissed`). Přihlášení platí **90 dní od poslední návštěvy** (`SESSION_COOKIE_AGE`, `SESSION_SAVE_EVERY_REQUEST`), protože aplikace z plochy má na iPhonu vlastní cookies. Bez service workeru a offline režimu (zatím). Instalace funguje jen přes HTTPS (nebo `localhost`). |
| Přihlášení / Odhlášení | Django auth, e-mail + heslo; pod formulářem odkazy *Zapomenuté heslo?* · *Vytvořit účet* (viz 4.2); špatné přihlášení: lehce červený menší text nad tlačítkem „E-mail nebo heslo není správně. Zkus to znovu.“ (snackbar byl zkoušen a zrušen: prohlížeč při automatickém vyplnění hesla hned schoval), obě pole červeně, kurzor v poli Heslo; u každého pole s heslem ikonka oka vpravo (zobrazit / skrýt, `app.js` obalí pole do `.password-field`); pravidla hesla Djanga s vlastními českými texty v tykání (`accounts/validators.py`) |
| **Přehled (dashboard)** | Barvy: jediná barva aplikace je indigo – `--primary` `#5b4bc4` (v tmavém `#a59af2`), `--primary-light` a `--primary-dark`; proměnné Pica `--pico-primary*` na něj ukazují (odkazy, tlačítka, zaškrtávátka); zelená, oranžová a červená patří jen hodnocení; zaoblení jednou škálou: karty 0,75rem, tlačítka a pole 0,5rem, drobnosti 0,25rem, kruh jen kolečko účtu a ⋯; jeden sloupec (max. 46rem, stejně na PC i mobilu), sekce jako karty; lišta s logem (duch zpoza kartičky, SVG v `templates/_logo.html`, favicon `static/favicon.svg`, ikona na plochu telefonu `static/icon.svg` → `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` a `manifest.webmanifest`; slogan *catch them all* jen na přihlášení, v liště jen duch a název; na telefonu jsou Statistiky a Nápověda v menu účtu) Vocaboo · ▶ Procvičit (pilulka s indigovým obrysem, stejně na mobilu, na každé stránce) · Statistiky · Nápověda (obojí na mobilu v menu účtu) · kolečko účtu (menu: e-mail, vzhled Den / Noc / Auto – `data-theme`, v `localStorage` prohlížeče –, Nastavení, Admin, Odhlásit); „+ Nový“ u nadpisu *Slovníky*, nad stromem pruh hledání (bez řádku součtů a bez věty o přetahování, ta je v nápovědě); bez viditelného nadpisu; Dnes (v testech, poprvé správně, naučeno, čas) s grafem za 7 dní, strom slovníků s počty za názvem (celkem / k opakování) |
| **Průvodce** (od 2026-11-02) | Krátké okno `<dialog id="tutorial">` přes přehled (`templates/_tutorial.html`, listování v `app.js`): jedna karta, jedna věc. **Vocaboo na plochu** (jen kde instalace jde a aplikace ještě neběží z plochy, stejně jako nabídka v Nastavení; tlačítko *Nainstalovat* funguje i tady), **Slovíčka přidáváš ve slovníku** (klepni na slovník, nahoře formulář *Nové slovíčko*; nový slovník přes *+ Nový*; přetažením jinam i do jiného slovníku) a **Procvičování** (▶︎ Procvičit v liště = několik slovíček ze slovníků, kolik a ze kterých nastaví kolečko profilu › Nastavení › Procvičit; ▶︎ Procvičit slovník = jen ten, *Nastavit* vedle). Obrázky jsou ze stejných prvků jako aplikace, oranžový rámeček ukazuje, o co jde; kolečko profilu se skutečným písmenem. Okno má výšku nejvyšší karty (karty v jedné buňce mřížky), tečky nad tlačítky *Přeskočit · Zpět · Další/Začít*. Otevře se samo jen novým účtům, dokud ho jednou nezavřou (*Přeskočit*, *Začít*, Esc → `POST tutorial_seen` → `User.seen_tutorial`); migrace dala dřívějším účtům `True`. Znovu přes `/?tour=1` (odkaz v nápovědě *Přehled*). Dokud je otevřený, kartička *Dej si Vocaboo na plochu* na přehledu není. |
| **Hledat** (`/search/`) | pole bez rámečku, jen šedý text „Hledat slovíčko…“ vpravo na řádku *Slovníky* vedle čísel, při psaní tenká čára pod ním (výsledky pod nadpisem), klávesa `/` (stránka `/search/` jen pro Enter bez JavaScriptu): hledá ve všech slovíčkách uživatele (varianty, věta a její překlad, poznámka) bez háčků a velikosti písmen, od 2 znaků, při psaní; nejdřív shoda ve slově/překladu, pak ve větě/poznámce; zvýrazněná shoda, slovníky (poslední 3 úrovně cesty), detail a ✎; max 50 (`vocabulary.services.search_terms`) |
| Přidání slovíčka | tlačítko během odesílání zamáčknuté s textem *Přidávám…* (`#term-form.htmx-request`); po přidání se řádek *✓ Přidáno: slovo → překlad* (bez názvu slovníku, ten je v nadpisu stránky) na 2 s rozsvítí světlým indigem (`--primary-light`) a zase zhasne (formulář je po každém slovíčku nový, takže se rozsvítí pokaždé); bez animace při `prefers-reduced-motion` |
| **Slovník** | Drobečková navigace, seznam slovíček (vyhledávání, řazení: podle data přidání (výchozí) / abecedně / podle termínu opakování), formulář pro přidání, výběr slovíček a jejich přesun / přidání do jiného slovníku, podslovníky (šipky ↑ ↓ pro pořadí), úprava, přesun a smazání slovníku, „▶ Procvičit slovník“ (stejný indigový obrys jako „▶ Procvičit“ v liště; obě test hned spustí, viz 6.1) s řádkem *… · Nastavit* |
| **Slovíčko** | Úprava variant, poznámky a kontextů v jednotlivých slovnících, stav opakování obou směrů, statistiky a historie (7.1) |
| Statistiky | Celkový přehled a problémová slovíčka (7.3, 7.4, fáze 2) |
| **Záložky** | Od 2026-11-02 jednotné pro nápovědu, nastavení a statistiky: ouška na horní hraně karty, aktuální má barvu karty a je k ní napojené (`templates/_tabs.html` + `div.tab-panel`); sekce uvnitř karty odděluje jen čára. Každá záložka je vlastní stránka. Na telefonu menší ouška v jednom řádku (při nedostatku místa se posunou do strany). Dřív podtržené odkazy, kterým Pico záporným okrajem ořezávalo první písmeno. |
| **Nápověda** | Záložky Slovníky, Slovíčka, Test, Přehled (dřív *Přehled a statistiky*, zkráceno kvůli telefonu); každá záložka je vlastní stránka (`/help/<záložka>/`). Tabulka tlačítek se generuje z `study/ratings.py`. Při změně funkce se aktualizuje i nápověda. |
| **▶︎ Procvičit** | viz 6.1 |
| **Test** | Jedna karta, velká tlačítka, ovladatelné palcem |
| **Souhrn testu** | viz 6.7 |
| **Nastavení** | Záložky (od 2026-11-02), každá s vlastním formulářem a *Uložit*, ukládá jen svoje pole (`SettingsForm.TABS`): **Aplikace** `/settings/` (jazyk aplikace, navrhovat překlad, instalace na plochu), **Procvičit** `/settings/practice/` (nahoře jen drobná šedá poznámka *Nastavení rychlého testu, který spustí tlačítko [▶︎ Procvičit] nahoře v liště nebo [▶︎ Procvičit slovník] u slovníku.*, obě tlačítka nakreslená šedě jako neklikací štítky `.button-sample` (`study.views._practice_note`, `format_html`); „nahoře v liště“, ne „na přehledu“: tlačítko je v liště na každé stránce (nadpis „Co spustí ▶︎ Procvičit“ uživateli působil mimo), stránka ▶︎ Procvičit, viz 6.1; strom má nadpis *Ze kterých slovníků*), **Cíle** `/settings/goals/` (*Denní cíl (min)*; od 2026-11-02 vlastní záložka: uživateli nezapadal do Procvičit, které je nastavení jednoho tlačítka; množné číslo, aby se vešly další cíle), **Kartička** `/settings/card/` (co kartička v testu ukazuje a přehrává: další významy, IPA, intervaly, 🔊 přehrát automaticky; staré `/settings/test/` a `/settings/audio/` na ni přesměrují), **Účet** `/settings/password/` (e-mail a změna hesla). Názvy záložek: *Procvičit* jako tlačítko ▶︎ Procvičit, aby byla vidět vazba; slovo *Test* v nastavení není (uživateli splývalo s Procvičit). |
| Vyhledávání | Napříč všemi slovníky (fáze 2) |

Všechny obrazovky jsou mobile-first. Test musí být pohodlný na telefonu (tlačítka dole, žádné drobné prvky).

---

## 9. Fáze

### Fáze 1 – MVP
- **Responzivní UI od začátku:** mobil i počítač, mobile-first
- Přihlášení e-mailem, uživatelské nastavení (účty zakládá admin ručně)
- Jazyky (admin, ISO 639-1)
- Vlastní User model od začátku
- Slovníky ve stromu (max. 5 úrovní, CRUD, přesun, pořadí šipkami ↑ ↓, přetahování na přehledu), jazykový pár v závorce u názvu, drobečková navigace
- Řazení slovíček ve slovníku (datum přidání / abecedně / termín opakování)
- Ruční přidávání slovíček: varianty na obou stranách, volitelná věta (píše ji uživatel), kontrola duplicit na obou stranách, přesun vybraných slovíček do jiného slovníku
- Homonyma v testu: věta jako nápověda, počet významů, další významy na zadní straně (vlastní i ze slovníku), rozestup
- Test: **jen volný režim** (zobrazit, zamyslet se, otočit, ohodnotit); oba směry i zamíchat
- Hodnocení 4 tlačítky s emoji (😎 🤔 😕 😵) a rostoucími intervaly (6.3), jako konstanta v kódu; legenda, klávesové zkratky
- Měření doby odpovědi (`think_ms`, `decide_ms`)
- Detail slovíčka: počty a historie odpovědí pro každý směr (7.1)
- ReviewState + ReviewLog
- Dashboard
- Běh lokálně (lokální PostgreSQL)

### Fáze 2
- Striktní režim (psaní odpovědi, nastavitelná tolerance)
- Výběr z 6
- Výběr významu přes LLM (viz 5.2): živé dotazy, sdílená cache, našeptávání; později předgenerovaný slovník častých slov
- Akce „rozdělit slovíčko“ a „sloučit slovíčka“
- Hlas na serveru (Piper) jako jednotná kvalita výslovnosti na všech zařízeních
- Hromadné přidání
- Vyhledávání (přes `unaccent`, takže `cau` najde `čau`)
- Zadávání variant jako „štítků“
- Statistiky: vizualizace u slovíčka, statistiky slovníků, celkový přehled, problémová slovíčka (sekce 7)
- PWA (manifest, ikona, instalace na plochu)
- Nasazení na vlastní server
- Registrace, reset hesla, odesílání e-mailů
- Denní limit nových slovíček

### Fáze 3
- Veřejné slovníky: zveřejnění, katalog, zkopírování (při kopii se slovíčka spojí s existujícími)
- Import titulků `.srt`
- Vlastní hodnoticí tlačítka (`RatingButton`), volba pořadí tlačítek
- Chytré návrhy intervalů (SM-2 / FSRS)
- Problémová slovíčka (vysoké `lapses`) a jejich procvičení
- Poslechový režim (slovíčko se přehraje a uživatel ho píše)
- Push notifikace „čeká tě X slovíček“

### Fáze 4
- Přidávání hlasem a z audia (mikrofon, soubor, Whisper)
- Srovnávání statistik s přáteli, žebříčky, nastavení soukromí
- Export a import (CSV, Anki)
- Případně nativní aplikace (Capacitor nebo API + nativní klient)

---

## 10. Otevřené otázky

1. **Jazyk UI:** předpoklad je jen čeština, texty se ale budou psát tak, aby šly později přeložit (Django i18n).
