# DATOVÁ TŘÍDA 
* slouží k ukládání dat 
* používáme to k tomu, abychom popsali, jaká bude struktura dat ukládaná v databázi 
* Aplikace potřebuje ukládat a zobrazovat různé kategorie, aby se poznámky daly snadněji organizovat
- **Category** - datová třída pro tabulku v databázi, obsahuje (1. id - primární klíč, který identifikuje každou kategorii, číslo... 2. name - název kategorie, jako je "práce", "osobní")
> `@Entity(tableName = "category_table") data class Category(@PrimaryKey(autoGenerate = true) val id: Int, val name: String)`
- **Note** - pro tabulku poznámek, obsahuje (1. id - primární klíč poznámky, 2. title - název poznámky, 3. content - obsah poznámky, 4. categoryId - pro propojení poznámky s konkrétní kategorií), aplikace potřebuje ukládat poznámky a přiřazovat je ke kategoriím
> `@Entity(tableName = "note_table") data class Note(@PrimaryKey(autoGenerate = true) val id: Int, val title: String, val content: String, val categoryId: Int? )`
- **NoteTagCrossRef** - propojení tabulky poznámek (Note) a tabulky štítků (Tag), jedná se o mnoho-na-mnoho vazbu, obsahuje (1. noteId - id poznámky, 2. tagId - id štítku)
> `@Entity(primaryKeys = ["noteId", "tagId"]) data class NoteTagCrossRef( val noteId: Int, val tagId: Int)`
- Tag - tabulka štítků, obsahuje (1. id - primární klíč, 2. name - název štítku jako je zde "důležité, "práce"), slouží k dalšímu označení poznámek 
> `@Entity(tableName = "tag_table") data class Tag(@PrimaryKey(autoGenerate = true) val id: Int, val name: String)`
# DAO - Data Access Object 
- DAO je rozhraní, které definuje metody pro přístup k databázi
- pomocí DAO můžeme data ukládat, mazat nebo načítat
- **CategoryDao** - rozhraní pro práci s tabulkou kategorii, obsahuje (1. insert(category: Category) – přidání nové kategorie, 2. getAllCategories() – načtení všech kategorií, 3. delete(category: Category) – smazání konkrétní kategorie)
- **NoteDao** - rozhraní pro práci s tabulkou poznámek, obsahuje (1. insert(note: Note) – přidání poznámky, 2. getAllNotes() – načtení všech poznámek, 3. delete(note: Note) – smazání poznámky, 4. getNotesByCategoryId(categoryId: Int) – načtení poznámek podle kategorie)
- **TagDao** - rozhraní pro práci s tabulkou která obsahuje štítky, obsahuje (1. insert(tag: Tag) – přidání nového štítku, 2. getAllTags() – načtení všech štítků)
# RecyclerView
- pokročilý nástroj pro zobrazení seznamů a mřížek dat v Android aplikaci
- flexibilní a výkonná verze staršího ListView, která umožňuje efektivní práci s větším množstvím dat
- komponenty (1. _LayoutManager_ - určuje rozložení (seznam, mřížka), 2. _Adapter_ - propojuje data a uživatelské rozhraní, 3. _ViewHolder_ - optimalizuje práci s jednotlivými položkami seznamu)
- **NoteAdapter** - Adaptér, který propojuje data (poznámky) s uživatelským rozhraním (RecyclerView), bez adaptéru by RecyclerView nemohl zobrazit seznam poznámek, obsahuje (1. onBindViewHolder – říká, jak zobrazit data jednotlivé poznámky, 2. Klikací akce: Mazání a úprava poznámky)
# Databáze 
- **NoteHubDatabase** - Abstraktní třída, která definuje samotnou databázi, obsahuje (1.Definuje DAO: `abstract val noteDao: NoteDao, abstract val categoryDao: CategoryDao`, 2.Anotace @Database: Říká, že třída reprezentuje databázi) 
> `@Database(entities = [Note::class, Category::class, Tag::class, NoteTagCrossRef::class], version = 1) abstract class NoteHubDatabase : RoomDatabase() { abstract val noteDao: NoteDao abstract val categoryDao: CategoryDao abstract val tagDao: TagDao }` 
- **NoteHubDataInstance** - Singleton, který zajistí, že databáze bude existovat pouze jednou v celé aplikaci, obsahuje (1.Metodu getDatabase(context: Context), která inicializuje databázi pomocí Room.databaseBuilder)
> `object NoteHubDatabaseInstance { @Volatile private var INSTANCE: NoteHubDatabase? = null fun getDatabase(context: Context): NoteHubDatabase { return INSTANCE ?: synchronized(this) { Room.databaseBuilder( context.applicationContext, NoteHubDatabase::class.java, "notehub_database" ).build().also { INSTANCE = it }  } } }`
