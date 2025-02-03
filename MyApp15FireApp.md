Toto slouží jako návod k vytvoření mého semestrálního projektu.

# ÚVOD
- aplikace má posloužit jednotce dobrovolných hasičů 
- umožňuje: 
1. přidat výjezd a upravit ho 
2. filtrovat dle kategorie 
3. seřazení a-z, z-a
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

#STRUKTURA PROJEKTU 
- při tvoření jsem se inspirovala projektem z hodiny kde byla tato struktura
>
# DATABÁZE 

#LOGIKA A UI 

# PŘIDAT, UPRAVIT, SMAZAT 

# ZÁVĚR 