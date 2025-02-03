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
## VYTVOŘENÍ ENTIT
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

## VYTVOŘENÍ DAO SOUBORŮ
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

## VYTVOŘENÍ DATABASE INSTANCE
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

## VZHLED
11.  activity_main.xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <!-- Spinner pro filtrování podle kategorie -->
    <Spinner
        android:id="@+id/spinnerFilterCategory"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentTop="true"
        android:spinnerMode="dropdown"
        android:layout_margin="16dp" />

    <!-- Tlačítko pro řazení podle názvu -->
    <Button
        android:id="@+id/btnSortByName"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_toEndOf="@id/spinnerFilterCategory"
        android:layout_marginStart="16dp"
        android:layout_marginTop="16dp"
        android:text="Řadit podle názvu"
        android:backgroundTint="@color/yellow"
        android:textColor="@color/dark_red"/>

    <!-- RecyclerView pro seznam poznámek -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_below="@id/spinnerFilterCategory"
        android:padding="20dp" />

    <!-- FAB pro přidání nové poznámky -->
   <com.google.android.material.floatingactionbutton.FloatingActionButton
        android:id="@+id/fabAddNote"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_alignParentEnd="true"
        android:layout_margin="16dp"
        android:contentDescription="Přidat poznámku"
        android:src="@drawable/icon_add"
        app:backgroundTint="@color/dark_red"
        app:tint="@color/yellow" />
</RelativeLayout>
12. vytvoření souboru dialog_add_note.xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="20dp">

    <EditText
        android:id="@+id/editTextTitle"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Název výjezdu" />

    <EditText
        android:id="@+id/editTextContent"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Podrobnosti"
        android:layout_marginTop="8dp" />

    <!-- Label pro kategorii -->
    <TextView
        android:id="@+id/labelCategory"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Typ zásahu"
        android:textSize="15dp"
        android:textStyle="bold"
        android:textColor="@color/red"
        android:layout_marginTop="20dp" />

    <!-- Spinner pro výběr jedné kategorie -->
    <Spinner
        android:id="@+id/spinnerCategory"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="8dp"
        android:spinnerMode="dropdown"
        />
</LinearLayout>
13. vytvoření souboru item_note.xml
<?xml version="1.0" encoding="utf-8"?>
<com.google.android.material.card.MaterialCardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginVertical="10dp"
    android:padding="20dp"
    app:cardElevation="6dp"
    app:cardBackgroundColor="@color/white">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="16dp">

        <TextView
            android:id="@+id/note_title"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Název výjezdu"
            android:textColor="@color/dark_red"
            android:textSize="18sp"
            android:textStyle="bold" />

        <TextView
            android:id="@+id/note_category"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Typ výjezd"
            android:textColor="@color/red"
            android:textSize="12sp"
            android:layout_marginTop="4dp" />

        <TextView
            android:id="@+id/note_content_preview"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Další informace o výjezdu a podrobnosti"
            android:maxLines="5"
            android:ellipsize="end"
            android:textColor="@color/orange"
            android:textSize="14sp"
            android:layout_marginTop="4dp" />

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="horizontal"
            android:layout_gravity="right">

            <!-- Ikonka pro editaci -->
            <ImageView
                android:id="@+id/icon_edit"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:padding="8dp"
                android:src="@drawable/icon_edit"
                android:contentDescription="Upravit zápis z výjezdu" />

            <!-- Ikonka pro mazání -->
            <ImageView
                android:id="@+id/icon_delete"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:padding="8dp"
                android:src="@drawable/icon_delete"
                android:contentDescription="Smazat poznámku" />
        </LinearLayout>
    </LinearLayout>
</com.google.android.material.card.MaterialCardView>

## PROPOJENÍ
### MainActivity.kt
- obsahuje:
1. inicializaci databáze
2. zobrazení seznamu výjezdů  pomocí RecyclerView
3. přidání, úprava a mazání výjezdů
4. filtrování a řazení výýjezdů podle kategorie a názvu
5. zobrazení dialogu pro přidání a editaci výjedu

1. proměnné
- isNameAscending – určuje, zda se seznam výjezdů řadí abecedně vzestupně či sestupně
- currentCategory – uchovává vybranou kategorii pro filtrování
- database – obsahuje instanci databáze Room
- incidentAdapter – adaptér pro RecyclerView, který zobrazuje výjezdy
2. onCreate - inicializace aplikace
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    title = "Výjezdy"
    binding = ActivityMainBinding.inflate(layoutInflater)
    setContentView(binding.root)

    // Inicializace databáze
    database = IncidentHubDatabaseInstance.getDatabase(this)
    insertDefaultCategories()
    insertDefaultTags()
    setupUI()

    // Inicializace RecyclerView
    binding.recyclerView.layoutManager = LinearLayoutManager(this)

    binding.fabAddNote.setOnClickListener {
        showAddIncidentDialog()
    }

    // Načtení výjezdů z databáze
    loadIncidents()
}

A. Nastaví titulek aktivity (title = "Výjezdy")
B. Inicializuje databázi (database = IncidentHubDatabaseInstance.getDatabase(this))
C. Vloží výchozí kategorie a štítky (insertDefaultCategories(), insertDefaultTags())
D. Zavolá setupUI(), která nastaví UI prvky
E. Nastaví RecyclerView (LinearLayoutManager)
F. Při kliknutí na tlačítko fabAddNote zobrazí dialog pro přidání výjezdu
G. Načte data z databáze (loadIncidents())

3. loadIncidents () - načtení a zobrazení výjezdů
private fun loadIncidents() {
    lifecycleScope.launch {
        var incidents = if (currentCategory == "Vše") {
            database.incidentDao().getAllIncidents().first()
        } else {
            val category = database.categoryDao().getCategoryByName(currentCategory)
            if (category != null) {
                database.incidentDao().getIncidentsByCategoryId(category.id).first()
            } else {
                emptyList()
            }
        }

        // Řazení podle názvu
        if (isNameAscending) {
            incidents = incidents.sortedWith(compareBy { it.title?.lowercase() ?: "" })
        } else {
            incidents = incidents.sortedWith(compareByDescending { it.title?.lowercase() ?: "" })
        }

        // Aktualizace RecyclerView
        incidentAdapter = IncidentAdapter(
            incidents = incidents,
            onDeleteClick = { incident -> deleteIncident(incident) },
            onEditClick = { incident -> editIncident(incident) },
            lifecycleScope = lifecycleScope,
            database = database
        )
        binding.recyclerView.adapter = incidentAdapter
    }
}

A. Načte výjezdy z databáze podle aktuálního filtru (currentCategory)
B. Seřadí výjezdy podle názvu (isNameAscending)
C. Předá data do RecyclerView pomocí IncidentAdapter

4. showAddIncidentDialog()
private fun showAddIncidentDialog() {
    val dialogView = layoutInflater.inflate(R.layout.dialog_add_note, null)
    val titleEditText = dialogView.findViewById<EditText>(R.id.editTextTitle)
    val contentEditText = dialogView.findViewById<EditText>(R.id.editTextContent)
    val spinnerCategory = dialogView.findViewById<Spinner>(R.id.spinnerCategory)

    lifecycleScope.launch {
        val categories = database.categoryDao().getAllCategories().first()
        val categoryNames = categories.map { it.name }
        val adapter = ArrayAdapter(this@MainActivity, android.R.layout.simple_spinner_item, categoryNames)
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
        spinnerCategory.adapter = adapter
    }

    val title = SpannableString("Přidat výjezd")
    title.setSpan(ForegroundColorSpan(Color.RED), 0, title.length, Spannable.SPAN_INCLUSIVE_INCLUSIVE)

    val dialog = AlertDialog.Builder(this)
        .setTitle(title)
        .setView(dialogView)
        .setPositiveButton("Přidat") { _, _ ->
            val title = titleEditText.text.toString()
            val content = contentEditText.text.toString()
            val selectedCategory = spinnerCategory.selectedItem.toString()

            lifecycleScope.launch {
                val category = database.categoryDao().getCategoryByName(selectedCategory)
                if (category != null) {
                    addIncidentToDatabase(title, content, category.id)
                }
            }
        }
        .setNegativeButton("Zrušit", null)
        .create()

    dialog.show()
}

A. Zobrazí dialogové okno s formulářem
B. Načte seznam kategorií a nastaví Spinner
C. Po kliknutí na tlačítko “Přidat” se výjezd uloží do databáze

5. deleteIncident() - mazání výjezdu a aktualizuje seznam
private fun deleteIncident(incident: Incident) {
    lifecycleScope.launch {
        database.incidentDao().delete(incident)
        loadIncidents()
    }
}

6. editIncident() - editace
private fun editIncident(incident: Incident) {
    val dialogView = layoutInflater.inflate(R.layout.dialog_add_note, null)
    val titleEditText = dialogView.findViewById<EditText>(R.id.editTextTitle)
    val contentEditText = dialogView.findViewById<EditText>(R.id.editTextContent)
    val spinnerCategory = dialogView.findViewById<Spinner>(R.id.spinnerCategory)

    titleEditText.setText(incident.title)
    contentEditText.setText(incident.content)

    val dialog = AlertDialog.Builder(this)
        .setTitle("Upravit výjezd")
        .setView(dialogView)
        .setPositiveButton("Uložit") { _, _ ->
            val updatedTitle = titleEditText.text.toString()
            val updatedContent = contentEditText.text.toString()

            lifecycleScope.launch {
                val updatedIncident = incident.copy(title = updatedTitle, content = updatedContent)
                database.incidentDao().update(updatedIncident)
                loadIncidents()
            }
        }
        .setNegativeButton("Zrušit", null)
        .create()

    dialog.show()
}

### IncidentAdapter.kt
- obsahuje:
  1. Připojení k Room databázi
  2. Zobrazení seznamu výjezdů v `RecyclerView`
  3. Možnost mazání a úpravy výjezdů
  4. Zobrazení kategorie výjezdu podle `categoryId`

1. proměnné
- `lifecycleScope` – umožňuje asynchronní operace (např. načítání kategorií)
- `database` – obsahuje instanci databáze Room
- `incidents` – seznam výjezdů, které se zobrazí v seznamu
- `onDeleteClick` – funkce pro mazání výjezdu
- `onEditClick` – funkce pro editaci výjezdu

2. onCreateViewHolder - vytvoření ViewHolderu
override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): IncidentViewHolder {
    val binding = ItemNoteBinding.inflate(LayoutInflater.from(parent.context), parent, false)
    return IncidentViewHolder(binding)
}

A. Načte XML layout (`item_note.xml`)
B. Vytvoří novou instanci `IncidentViewHolder`
C. Vrátí ji `RecyclerView`

3. getItemCount() - počet záznamů
override fun getItemCount() = incidents.size

A. Vrátí počet výjezdů v seznamu

4. onBindViewHolder() - propojení dat s UI
override fun onBindViewHolder(holder: IncidentViewHolder, position: Int) {
    val incident = incidents[position]
    holder.bind(incident)
}

A. Získá výjezd na dané pozici
B. Předá jej metodě `bind()`, která nastaví data do UI

5. IncidentViewHolder - práce s jedním záznamem
inner class IncidentViewHolder(private val binding: ItemNoteBinding) : RecyclerView.ViewHolder(binding.root) {

    fun bind(incident: Incident) {
        binding.noteTitle.text = incident.title
        binding.noteContentPreview.text = incident.content

        // Ověření, zda categoryId není null
        val categoryId = incident.categoryId
        if (categoryId != null) {
            lifecycleScope.launch {
                val category = database.categoryDao().getCategoryById(categoryId)
                if (category != null) {
                    binding.noteCategory.text = category.name  // Zobrazíme název kategorie
                } else {
                    binding.noteCategory.text = "Neznámá kategorie"
                }
            }
        } else {
            binding.noteCategory.text = "Bez kategorie"
        }
    }
}

A. Zobrazí **název výjezdu (`noteTitle`)**  
B. Zobrazí **obsah výjezdu (`noteContentPreview`)**  
C. **Načte kategorii** z databáze podle `categoryId`  
D. Pokud kategorie neexistuje → zobrazí `"Neznámá kategorie"`  

6. Ikona pro mazání výjezdu
binding.iconDelete.setOnClickListener {
    AlertDialog.Builder(itemView.context)
        .setTitle("Smazat výjezd")
        .setMessage("Opravdu chcete toto hlášení z výjezdu smazat?")
        .setPositiveButton("Ano") { _, _ ->
            onDeleteClick(incident)
        }
        .setNegativeButton("Ne", null)
        .show()
}

A. Kliknutí na ikonu smaže výjezd  
B. **Zobrazí dialogové okno** pro potvrzení mazání  
C. Po kliknutí na **"Ano"** se zavolá `onDeleteClick(incident)`

7. Ikona pro editaci výjezdu
binding.iconEdit.setOnClickListener {
    onEditClick(incident)
}

A. Kliknutí na ikonu zavolá `onEditClick(incident)`  
B. Otevře dialog pro **úpravu výjezdu**


