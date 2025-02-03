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
> * apply false znamená, že plugin je připraven k použití, ale aktivuje se pouze tam, kde ho potřebujeme (Module: app)# STRUKTURA PROJEKTU 

***

# STRUKTURA PROJEKTU 
- při tvoření jsem se inspirovala projektem z hodiny kde byla tato struktura
- bohužel jsem zde zapomněla rozdělit to do složek, zde je správná verze jak by se měl projekt dělit:
1.Entity (Incident.kt, Category.kt, Tag.kt, IncidentTagCrossRef.kt)
2. DAO (IncidentDao.kt, CategoryDao.kt, TagDao.kt, IncidentTagDao.kt)
3. Database Instance (IncidentHubDatabase.kt, IncidentHubDatabaseInstance.kt)


> **Category** -> ponechala jsem stejný název 
>> kategorie výjezdů 

> **CategoryDao** -> ponechala jsem stejný název
>> operace nad kategoriemi 

> **Note** -> název vyměněn za Incident 
>> reprezentuje výjezd

> **NoteAdapter** -> název vyměněn za IncidentAdapter
>> adaptér pro RecycleView
>>> widget, který je flexibilnější a pokročilejší verzí GridView a ListView
>>> Jedná se o kontejner pro zobrazení velkých datových sad, které lze efektivně posouvat při zachování omezeného počtu zobrazení
>>> Widget RecyclerView můžete použít, když máte kolekce dat, jejichž prvky se za běhu mění v závislosti na síťové události nebo akci uživatele

> **NoteDao** -> název vyměněn za IncidentDao
>> operace nad výjezdy

> **NoteHubDatabase** -> název vyměněn za IncidentHubDatabase
>> definice databáze 

> **NoteHubDatabaseInstance** -> název vyměněn za IncidentHubDatabaseInstance
>> singleton (=jedináček - název pro návrhový vzor používaný při programování) pro získání instance (=jednotlivý, konkrétní výskyt (případ, příklad) něčeho)

> **NoteTagCrossRef** -> název vyměněn za IncidentTagCrossRef
>> vazební tabulka pro štítky 

> **NoteTagDao** -> název vyměněn za IncidentTagDao
>> vazba mezi jednotlivými výjezdy a štítky 

> **Tag** -> ponechala jsem stejný název
>> štítky pro výjezdy 

> **TagDao** -> ponechala jsem stejný název
>> operace nad štítky 

> **MainActivity.kt** 
>> správa UI a interakce 

> **activity_main.xml**
>> hlavní rozhraní 

> **dialog_add_note.xml**
>> dialog pro přidání výjezdu 

> **item_note.xml**
>> šablona jak má vypadat poznámka z výjezdu 

***

# DATABÁZE 
1. Incident.kt 
> @Entity(tableName = "incident_table")
data class Incident(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val title: String,
    val content: String,
    val categoryId: Int? = null
)
>> * @Entity → Označuje, že tato třída reprezentuje tabulku v Room databázi
>> * tableName = "incident_table" → Určuje název tabulky v databázi
>> * @PrimaryKey → Definuje primární klíč tabulky
>> * autoGenerate = true → Primární klíč se automaticky generuje (SQLite sama přidělí číslo)
>> * val id: Int = 0 → ID výjezdu, výchozí hodnota je 0, ale při vložení se vygeneruje nové unikátní ID
>> * Sloupec title obsahuje název výjezdu, například: "Požár rodinného domu"
>> * Sloupec content obsahuje podrobný popis výjezdu, například: "Jednotka vyjela k požáru domu v obci XY. Požár lokalizován během 30 minut."
>> * Int? znamená, že hodnota může být null (není nutné přiřadit kategorii), například: "Požár", "Dopravní nehoda", "Technická pomoc"

2. IncidentDao.kt 
> @Dao
interface IncidentDao {
    @Insert suspend fun insert(incident: Incident)
    @Update suspend fun update(incident: Incident)
    @Delete suspend fun delete(incident: Incident)

    @Query("SELECT * FROM incident_table ORDER BY id DESC")
    fun getAllIncidents(): Flow<List<Incident>>
}

3. IncidentHubDatabase.kt
> @Database(entities = [Incident::class, Category::class, Tag::class, IncidentTagCrossRef::class], version = 1)
abstract class IncidentHubDatabase : RoomDatabase() {
    abstract fun incidentDao(): IncidentDao
    abstract fun categoryDao(): CategoryDao
    abstract fun tagDao(): TagDao
}

# LOGIKA A UI 
1. activity_main.xml - hlavní rozhraní 
> <Spinner
    android:id="@+id/spinnerFilterCategory"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_margin="16dp" />

<Button
    android:id="@+id/btnSortByName"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Řadit podle názvu"/>

2. RecyclerView adaptér v IncidentAdapter.kt 
> class IncidentAdapter(
    private val incidents: List<Incident>,
    private val onDeleteClick: (Incident) -> Unit,
    private val onEditClick: (Incident) -> Unit
) : RecyclerView.Adapter<IncidentAdapter.IncidentViewHolder>() {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): IncidentViewHolder {
        val binding = ItemNoteBinding.inflate(LayoutInflater.from(parent.context), parent, false)
        return IncidentViewHolder(binding)
    }

    override fun getItemCount() = incidents.size

    override fun onBindViewHolder(holder: IncidentViewHolder, position: Int) {
        val incident = incidents[position]
        holder.bind(incident)
    }
}

# PŘIDAT, UPRAVIT, SMAZAT 
1. přidání výjezdu v MainActivity.kt 
> private fun addIncidentToDatabase(title: String, content: String, categoryId: Int) {
    lifecycleScope.launch {
        val newIncident = Incident(title = title, content = content, categoryId = categoryId)
        database.incidentDao().insert(newIncident)
        loadIncidents()
    }
}

2. editace výjezdu v MainActivity.kt 
> private fun editIncident(incident: Incident) {
    val updatedIncident = incident.copy(title = "Nový název", content = "Upravený obsah")
    lifecycleScope.launch {
        database.incidentDao().update(updatedIncident)
        loadIncidents()
    }
}

3. mazání výjezdu v MainActivity.kt 
> private fun deleteIncident(incident: Incident) {
    lifecycleScope.launch {
        database.incidentDao().delete(incident)
        loadIncidents()
    }
}
# ZÁVĚR 