# Možnosti a principy ukládání dat pro Android aplikace
## 1. SharedPreferences
- Popis: Ukládání jednoduchých dat ve formě klíč-hodnota. 
- Použití: Pro ukládání malých objemů dat, např. uživatelských nastavení nebo preferencí.
- Výhody: Jednoduchá implementace, vhodné pro textové a číselné hodnoty.
- Nevýhody: Není vhodné pro ukládání složitějších datových struktur či větších objemů dat.

## 2. External Storage
- Popis: Ukládání dat na externí paměťové úložiště (např. SD karta nebo sdílené interní úložiště).
- Použití: Pro ukládání velkých souborů (obrázky, videa, audio).
- Výhody: Dostatek úložného prostoru.
- Nevýhody: Nižší úroveň zabezpečení, přístupné jiným aplikacím a uživatelům.

## 3. SQLite
- Popis: Relationalní databáze integrovaná přímo v Androidu.
- Použití: Pro ukládání strukturovaných dat v tabulkách.
- Výhody: Podpora složitějších dotazů (SQL), integrita dat.
- Nevýhody: Nutnost spravovat schéma databáze, manuální správa verzí databáze.

## 4. Room Database
- Popis: Abstraktní vrstva nad SQLite, která usnadňuje práci s databázemi.
- Použití: Pro ukládání strukturovaných dat, využívá se pro jednodušší správu databází v aplikacích.
- Výhody: Lepší podpora práce s objekty (ORM), jednodušší správa migrací databáze.
- Nevýhody: Přesto vyžaduje definování schémat a verzování databáze.

## 5. Content Providers
- Popis: Rozhraní pro sdílení dat mezi aplikacemi.
- Použití: Pro sdílení dat mezi aplikacemi (např. kontakty, multimediální obsah).
- Výhody: Umožňuje sdílení dat mezi aplikacemi a systémy.
- Nevýhody: Složitější implementace, vyšší úroveň bezpečnosti je nutná.

## 6. DataStore
- Popis: Novější alternativa k SharedPreferences založená na Jetpacku a protokolu Kotlin coroutines.
- Použití: Ukládání klíč-hodnota dat, ale s většími možnostmi, např. asynchronní operace.
- Výhody: Bezpečnější a efektivnější než SharedPreferences, podporuje i složitější datové struktury.
- Nevýhody: Novější technologie, tudíž menší komunita a méně podpory než u tradičních metod.

## 7. Cloud-based storage
- Popis: Ukládání dat v cloudu (např. Firebase, Google Drive).
- Použití: Pro synchronizaci a ukládání dat na vzdálených serverech.
- Výhody: Přístup k datům odkudkoliv, snadná synchronizace mezi zařízeními.
- Nevýhody: Závislost na připojení k internetu, potenciální náklady spojené s ukládáním velkých objemů dat.

### Shrnutí
- Výběr vhodné metody závisí na potřebách aplikace
- Pro jednoduché hodnoty a preference se používá **SharedPreferences** nebo **DataStore**
- Pro větší strukturovaná data jsou vhodné **SQLite** nebo **Room Database**
- Pokud aplikace vyžaduje práci se soubory, používá se **External Storage**, a pro sdílení dat mezi aplikacemi jsou ideální **Content Providers**
- Nakonec pro cloudové řešení je ideální **Cloud-based storage**.