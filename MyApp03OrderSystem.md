## 1. VYTVOŘENÍ LAYOUTU 
* **Linear Layout** - zarovnání všech potomků v jednom směru (lze zvolit zda horizontálně či vertikálně)
***

## 2. UI prvky 
* **TextView** - umístíme do něj text "Jaký kaktus si chceš objednat?" 
* **RadioGroup** - zajistí, že bude vždy vybraný jeden RadioButton -> ten zas nám umožní vybrat jeden ze 3 kaktusů 
* **CheckBox** - využíváme pokud chceme zaškrtnout volbu 
* **Button** - tlačítko pro odeslání objednávky 
* **ImageView** - zobrazuje obrázek který je zrovna zvolený pomocí RadioButtnu 
* **TextView** - zobrazí se nám zde vše co jsme si zaškrtli 
***

## 3. VieWBinding - v Build.gradle.kts
* nahrazuje "finfViewById"
* ```buildFeatures {viewBinding = true}```
* BuildFeatures = povoluje nebo zakazuje specifické funkce, umožní flexibilitu při vývoji a využití moderních nástrojů 
1. VieWBinding - Aktivuje View Binding, což umožňuje snadný přístup k UI prvkům
1. DataBinding - Umožňuje používat XML k vázání dat přímo na UI komponenty
1. Compose - Aktivuje Jetpack Compose, nový moderní nástroj pro tvorbu UI
1. ML Model Binding - Usnadňuje integraci strojového učení (Machine Learning) do aplikací
```android {
    buildFeatures {
        viewBinding true
        dataBinding false
        compose false
    }
}```

***

## 4. Logika v MainActivity.kt
* A. změna obrázku podle toho co vybereme v RadioButtnu 
> ```binding.radioGroupKaktus.setOnCheckedChangeListener { _, checkedId -> when (checkedId) { R.id.kaktus_1 -> binding.imageBike.setImageResource(R.drawable.kaktus1)```
```R.id.kaktus_2 -> binding.imageBike.setImageResource(R.drawable.kaktus2)```
```R.id.kaktus_3 -> binding.imageBike.setImageResource(R.drawable.kaktus3) }}```
* B. zpracování objednávky a shrnutí do TextView 
> ```val selectedKaktus = when (binding.radioGroupKaktus.checkedRadioButtonId) {```
>     ```R.id.kaktus_1 -> "Kaktus 1"```
>     ```R.id.kaktus_2 -> "Kaktus 2"```
>     ```R.id.kaktus_3 -> "Kaktus 3"```
>     ```else -> "Žádný kaktus" }```
* C. vytvoření seznamu vybraných doplňků 

> ```val options = mutableListOf<String>()```
> ```if (binding.checkboxBetterFork.isChecked) options.add("Víc pichlavý")```
> ```if (binding.checkboxBetterSaddle.isChecked) options.add("Hezčí vzhled do kanceláře")```
> ```if (binding.checkboxCarbonHandlebar.isChecked) options.add("Moderní vzhled")```
> ```val summary = "Kaktus: $selectedKaktus\nDoplňky: ${if (options.isEmpty()) "Žádné" else options.joinToString(", ")}"```
> ```binding.tvSummary.text = summary```