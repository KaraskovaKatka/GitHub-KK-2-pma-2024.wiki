# POSTUP ZALOŽENÍ PROJEKTU 
1. otevřít android studio 
1. Nový projekt -> Empty Views Activity 
> 1.  **Name**: MyApp01LinearLayout 
> 1.  **Save location**: najít svůj depozitář -> vytvořit do něj složku s názvem projektu (v mém případě: /Users/katerinakaraskova/Desktop/GitHub-KK-2-pma-2024/MyApp01LinearLayout) 
> 1. **Language**: kotlin 
> 1. **Minimum SDK**: API 24 ("Nougat"; Android 7.0) _Minimum SDK = Software development kit = devkit_
# POSTUP TVORBY APLIKACE
## `activity_main.xml`
1. vytvoření rozložení vzhledu v aktivity_main.xml 
> * využijeme Linear Layout -> <LinearLayout _napíšeme parametry co musí obsahovat_ /> do prvního lineární layoutu vložíme 2x `<EditText>` (1. pro "Zadejte jméno", 2. pro "Zadejte příjmení")
>> * android:layout_width="match_parent" -> definujeme tím šířku prvku, "match_parent" znamená že prvek zabere celou dostupnou šířku svého rodičovského prvku 
>> * android:layout_height="wrap_content" -> definujeme tím výšku prvku, "wrap_content" znamená že prvek se přizpůsobí na minimální velikost potřebnou pro svůj obsah 
>> *  android:orientation="horizontal" -> určuje jak budou prvky uspořádané v daném layoutu
>>> "horizontal" -> prvky budou vedle sebe v jednom řádku (zleva doprava), využíváme pro řádky s formulářovými políčky ("jméno" "příjmení")
>>>"vertical" -> prvky budou pod sebou ve sloupci, využíváme pro tlačítka vedle sebe ("odeslat" "vymazat")
>> * android:layout_marginBottom="20dp" -> definuje nám vnější prostor (margin) od dalšíh prvků, jedná se o prostor mimo vlastní hranice prvku 
>>> android:layout_marginLeft -> nastaví margin vlevo
>>> android:layout_marginTop -> nastaví margin nahoře
>>> android:layout_marginRight -> nastaví margin vpravo
>>> android:layout_marginBottom -> nastaví margin dole
2. vložení parametrů do `<EditText>`