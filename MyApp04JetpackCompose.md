# 1. Co to je?
* Jetpack Compose je moderní nástroj pro tvorbu uživatelského rozhraní (UI) v aplikacích pro Android
* Nahrazuje tradiční XML layouty a umožňuje psát celé UI přímo v Kotlinu
* Jedná se o deklarativní přístup k tvorbě UI, což znamená, že popisujete, jak má UI vypadat, místo toho, abyste definovali konkrétní kroky, jak ho vykreslit
# 2. Výhody
## A) JEDNODUCHOST 
* Vše je psáno v Kotlinu, takže není potřeba pracovat se dvěma různými soubory (XML a Kotlin)
 * Snadnější a rychlejší čtení i úprava kódu
## B) DEKLARATIVNÍ PŘÍSTUP
* Místo složité manipulace s UI (např. změny přes findViewById) stačí definovat, jak má UI vypadat pro aktuální stav
## C) ZNOVUPOUŽITELNOST 
 * Jednotlivé komponenty lze snadno opakovaně použít.
 *  UI prvky (Composable funkce) jsou modulární.
## D) REAKTIVITA
 * UI se automaticky aktualizuje, když se změní data (např. pomocí State nebo remember)
## E) DÉLKA KÓDU
 * Jetpack Compose zkracuje a zjednodušuje tvorbu UI oproti XML
## F) INTEGRACE
* Snadná práce s knihovnami jako Navigation, Room, ViewModel atd. 
# 3. ZÁKLADNÍ POJMY 
## Composable funkce
* Snadná práce s knihovnami jako Navigation, Room, ViewModel atd. 
_```@Composable`
fun Greeting(name: String) {
    Text(text = "Ahoj, $name!")
}```_
## Scaffold 
* Umožňuje vytvořit základní rozložení aplikace (TopBar, BottomBar, FloatingActionButton atd.)
_```Scaffold(
    topBar = { TopAppBar(title = { Text("Nadpis") }) },
    content = { Text("Obsah aplikace") }
)```_
## State (stav) 
* Jetpack Compose pracuje se stavem aplikace
* Když se stav změní, UI se automaticky překreslí
* Použití remember: `var text by remember { mutableStateOf("Hello!") }`
## Modifiers
* Slouží k přizpůsobení a formátování UI prvků
* Např. změna velikosti, zarovnání, barvy atd.: _`Modifier.fillMaxWidth().padding(16.dp)`_
## Material Design 
* Jetpack Compose má integrovanou podporu pro Material Design, což umožňuje snadno vytvářet moderní a konzistentní UI
# 4. Jak Jetpack Compose funguje
## Deklarativní vykreslování
* UI je popsáno jako strom komponent (např. Text, Button, Column)
* Každá změna dat (stavu) způsobí překreslení odpovídající části stromu
## Reaktivní systém
* Když se změní hodnota State, Compose automaticky aktualizuje příslušné prvky UI.
## Jetpack knihovny
* Compose snadno spolupracuje s Jetpack knihovnami jako ViewModel, Navigation, LiveData nebo Room.