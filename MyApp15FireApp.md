Toto slouží jako návod k vytvoření mého semestrálního projektu.

# ÚVOD
- aplikace má posloužit jednotce dobrovolných hasičů 
- umožňuje: 
1. přidat výjezd a upravit ho 
2. filtrovat dle kategorie 
3. seřazení a-z, z-a

***

# NASTAVENÍ PROJEKTU 
1. je třeba upravit build.gradle.kts (Module:app) soubor 
> 1. plugins {... id("com.google.devtools.ksp")}
> 2. android{... compileSdk = 35 ...}
> 3. android{... compileSdk = 35 ... buildFeatures{viewBinding = true }}
> 4. dependencies { val room_version = "2.6.1"
    // Room dependencies
    implementation("androidx.room:room-runtime:$room_version")
    implementation("androidx.room:room-ktx:$room_version") // Přidání room-ktx pro Coroutines
    ksp("androidx.room:room-compiler:$room_version") ...}
2. v build.gradle.kts (Project: MyApp15FireApp) je potřeba přidat 
> plugins { ...     id("com.google.devtools.ksp") version "2.0.21-1.0.27" apply false }
3. libs.version.toml 
> zde se muselo dodat [versions] ... roomCommon = "2.6.1" roomKtx = "2.6.1" [libraries] ... androidx-room-common = { group = "androidx.room", name = "room-common", version.ref = "roomCommon" } androidx-room-ktx = { group = "androidx.room", name = "room-ktx", version.ref = "roomKtx" }
4. odůvodnění 
> * compileSdk = 35 znamená, že aplikace bude kompilována s nejnovějšími API Androidu 14
> * Díky tomu získáme nejnovější optimalizace a funkce Androidu
> * Zajistí kompatibilitu s nejnovější verzí knihoven, například Material Components a Room
> * ViewBinding usnadňuje práci s XML prvky v Kotlinu
> * Není potřeba používat findViewById(), protože ViewBinding generuje vazby automaticky
> * Zvyšuje bezpečnost kódu – při změně názvů ID v XML se projeví ihned v kódu
> * Odstraní nutnost používání ButterKnife, který je zastaralý
> * Aktualizace Room na verzi 2.6.1 → Nová verze přináší opravy chyb a lepší podporu Coroutines
> * Přidání room-ktx → Zajišťuje snadnější práci s Coroutines, což zlepší asynchronní operace
> * Použití ksp("androidx.room:room-compiler:$room_version") místo kapt → Rychlejší a efektivnější generování databázového kódu
> * KSP plugin musí být deklarován v build.gradle.kts (Project), aby se dal použít v modulech
> * apply false znamená, že plugin je připraven k použití, ale aktivuje se pouze tam, kde ho potřebujeme (Module: app)
***

# STRUKTURA PROJEKTU
- při tvoření jsem se inspirovala projektem z hodiny kde byla tato struktura
- bohužel jsem zde zapomněla rozdělit to do složek, zde je správná verze jak by se měl projekt dělit:
1. Entity (Incident.kt, Category.kt, Tag.kt, IncidentTagCrossRef.kt)
2. DAO (IncidentDao.kt, CategoryDao.kt, TagDao.kt, IncidentTagDao.kt)
3. Database Instance (IncidentHubDatabase.kt, IncidentHubDatabaseInstance.kt)
4. UI vrstva (activity_main.xml, dialog_add_note.xml, item_note.xml)
5. hlavní kód (MainActivity.kt, IncidentAdapter.kt)

## POPIS SOUBORŮ
### ENTITY
> **Category**
>> - ponechala jsem stejný název
>> - kategorie výjezdů

> **Note**
>> - název vyměněn za Incident
>> - reprezentuje výjezdy hasičů

> **Tag**
>> - ponechala jsem stejný název
>> - štítky pro výjezdy

> **NoteTagDao**
>> - název vyměněn za IncidentTagDao
>> - vazba mezi jednotlivými výjezdy a štítky

### DAO
> **CategoryDao**
>> - ponechala jsem stejný název
>> - operace nad kategoriemi

> **NoteDao**
>> - název vyměněn za IncidentDao
>> - operace nad výjezdy

> **TagDao**
>> - ponechala jsem stejný název
>> - operace nad štítky

> **NoteTagCrossRef**
>> - název vyměněn za IncidentTagCrossRef
>> - vazební tabulka pro štítky

### DATABASE INSTANCE
> **NoteHubDatabase**
>> - název vyměněn za IncidentHubDatabase
>> - definice databáze

> **NoteHubDatabaseInstance**
>> - název vyměněn za IncidentHubDatabaseInstance
>> - singleton (=jedináček - název pro návrhový vzor používaný při programování) pro získání instance (=jednotlivý, konkrétní výskyt (případ, příklad) něčeho)

### UI
> **activity_main.xml**
>> - hlavní rozhraní

> **dialog_add_note.xml**
>> - dialog pro přidání výjezdu

> **item_note.xml**
>> - šablona jak má vypadat poznámka z výjezdu

### HLAVNÍ KÓD
> **MainActivity.kt**
>> - správa UI a interakce

> **NoteAdapter** -> název vyměněn za IncidentAdapter
>> - adaptér pro RecycleView
>>> - widget, který je flexibilnější a pokročilejší verzí GridView a ListView
>>> - Jedná se o kontejner pro zobrazení velkých datových sad, které lze efektivně posouvat při zachování omezeného počtu zobrazení
>>> - Widget RecyclerView můžete použít, když máte kolekce dat, jejichž prvky se za běhu mění v závislosti na síťové události nebo akci uživatele


***
# POSTUP 
1. vytvoření souboru Incident.kt
@Entity(tableName = "incident_table")
data class Incident(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val title: String,
    val content: String,
    val categoryId: Int? = null  // Odkaz na kategorii výjezdu
)
2. vytvoření souboru Category.kt
@Entity(tableName = "category_table")
data class Category(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val name: String  // Název kategorie výjezdu
)
3. vytvoření souboru Tag.kt
@Entity(tableName = "tag_table")
data class Tag(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val name: String  // Název štítku
)
4. vytvoření souboru IncidentTagCrossRef.kt
@Entity(tableName = "incident_tag_cross_ref", primaryKeys = ["incidentId", "tagId"])
data class IncidentTagCrossRef(
    val incidentId: Int,  // Odkaz na výjezd
    val tagId: Int  // Odkaz na štítek
)
5. vytvoření souboru IncidentDao.kt
@Dao
interface IncidentDao {
    @Insert suspend fun insert(incident: Incident)
    @Update suspend fun update(incident: Incident)
    @Delete suspend fun delete(incident: Incident)

    @Query("SELECT * FROM incident_table ORDER BY id DESC")
    fun getAllIncidents(): Flow<List<Incident>>
}
6. vytvoření souboru CategoryDao.kt
@Dao
interface CategoryDao {
    @Insert suspend fun insert(category: Category)
    @Update suspend fun update(category: Category)
    @Delete suspend fun delete(category: Category)

    @Query("SELECT * FROM category_table ORDER BY name ASC")
    fun getAllCategories(): Flow<List<Category>>
}
7. vytvoření souboru TagDao.kt
@Dao
interface TagDao {
    @Insert suspend fun insert(tag: Tag)
    @Update suspend fun update(tag: Tag)
    @Delete suspend fun delete(tag: Tag)

    @Query("SELECT * FROM tag_table ORDER BY name ASC")
    fun getAllTags(): Flow<List<Tag>>
}
8. vytvoření souboru IncidentTagDao.kt
@Dao
interface IncidentTagDao {
    @Insert suspend fun insert(incidentTagCrossRef: IncidentTagCrossRef)

    @Query("""
        SELECT * FROM tag_table 
        INNER JOIN incident_tag_cross_ref 
        ON tag_table.id = incident_tag_cross_ref.tagId 
        WHERE incident_tag_cross_ref.incidentId = :incidentId
    """)
    fun getTagsForIncident(incidentId: Int): Flow<List<Tag>>
}
9. vytvoření souboru IncidentHubDatabase.kt
@Database(entities = [Incident::class, Category::class, Tag::class, IncidentTagCrossRef::class], version = 1)
abstract class IncidentHubDatabase : RoomDatabase() {
    abstract fun incidentDao(): IncidentDao
    abstract fun categoryDao(): CategoryDao
    abstract fun tagDao(): TagDao
}
10. vytvoření souboru IncidentHubDatabaseInstance.kt
object IncidentHubDatabaseInstance {
    @Volatile private var INSTANCE: IncidentHubDatabase? = null

    fun getDatabase(context: Context): IncidentHubDatabase {
        return INSTANCE ?: synchronized(this) {
            val instance = Room.databaseBuilder(
                context.applicationContext,
                IncidentHubDatabase::class.java,
                "incidenthub_database"
            ).build()
            INSTANCE = instance
            instance
        }
    }
}
11. úprava activity_main.xml
<Spinner android:id="@+id/spinnerFilterCategory" ... />
<Button android:id="@+id/btnSortByName" ... />
<androidx.recyclerview.widget.RecyclerView android:id="@+id/recyclerView" ... />
12. vytvoření souboru dialog_add_note.xml
<EditText android:id="@+id/editTextTitle" ... />
<EditText android:id="@+id/editTextContent" ... />
<Spinner android:id="@+id/spinnerCategory" ... />
13. vytvoření souboru item_note.xml
<TextView android:id="@+id/note_title" ... />
<TextView android:id="@+id/note_category" ... />
<TextView android:id="@+id/note_content_preview" ... />
14. úprava MainActivity.kt
class MainActivity : AppCompatActivity() {
    private lateinit var database: IncidentHubDatabase

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        database = IncidentHubDatabaseInstance.getDatabase(this)
        loadIncidents()
    }

    private fun loadIncidents() {
        lifecycleScope.launch {
            database.incidentDao().getAllIncidents().collect { incidents ->
                ...
            }
        }
    }
}
15. vytvoření a úprava IncidentAdapter.kt
15.1 základ 
class IncidentAdapter(...) : RecyclerView.Adapter<IncidentAdapter.IncidentViewHolder>() {
    ...
}
