* Data zadaná uživatelem v první aktivitě (MainActivity) jsou přenesena do druhé aktivity (SecondActivity), která je následně předá třetí aktivitě (ThirdActivity)
# FUNKCE APLIKACE 
1. MainActivity
* Umožňuje uživateli zadat text do pole (EditText)
* Data jsou odeslána do SecondActivity po kliknutí na tlačítko „Odeslat na druhou aktivitu“
*Obsahuje TopAppBar (název: Hlavní Aktivita)
2. SecondActivity
* Přijímá data z MainActivity a zobrazí je v TextView
* Obsahuje tlačítko, které přejde na ThirdActivity a odešle nová data
* Obsahuje TopAppBar (název: Druhá Aktivita)
3. ThirdActivity
* Přijímá data z SecondActivity a zobrazí je v TextView
* Obsahuje TopAppBar (název: Třetí Aktivita)
# POUŽITÉ TECHNOLOGIE 
1. View Binding
* Efektivní přístup k UI prvkům ve všech aktivitách
* Nahrazuje findViewById
2. Intenty
* Pro přenos dat mezi aktivitami jsme použili Intent
* _putExtra_ pro odeslání dat
* _getStringExtra_ pro příjem dat
3. TopAppBar:
* Každá aktivita obsahuje TopAppBar pro jednotný vzhled a název aktivity
4. AndroidManifest.xml
* Všechny tři aktivity byly registrovány v manifestu