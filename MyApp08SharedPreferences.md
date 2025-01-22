* načtení dat i po uzavření aplikace
* =Jednoduchý mechanismus pro ukládání dat v podobě klíč-hodnota
* `getSharedPreferences(name, mode)` - Slouží k získání objektu SharedPreferences.
* `edit ()` - k vytvoření editoru pro úpravu dat 
* `putString(key, value)` - ukládaná text pod time klíšem  
* `apply()` - asynnchroně uloží změny 
* `getString(key, defaultValue)` - načte tu hodnotu co se nachází pod tím "klíčem" nebo vrátí výchozí hodnotu 
# VÝHODY 
1. Jednoduchost
* Ideální pro malé objemy dat, např. uživatelská nastavení nebo poznámky
2. Rychlost
* Data jsou načítána přímo z úložiště, což je rychlé a efektivní
3. Bezpečnost
* Data jsou uložena v soukromém režimu aplikace, takže je nemůže číst jiná aplikace