- Tento návod popisuje krok za krokem, jak byla vytvořena aplikace MyApp14ChristmasApp v Android Studiu pomocí Kotlinu a XML pro uživatelské rozhraní
- Aplikace obsahuje adventní sušenkový kalendář, kde si uživatel může virtuálně otevírat sušenky (a nepřibere po nich jako s opravdovým kalendářem) a sledovat, kolik mu jich zbývá do Vánoc 
# Vytvoření projektu v android studiu 
1.	Otevřeme Android Studio a vytvoříme nový projekt s názvem MyApp14ChristmasApp
2.	Vybereme Empty Views Activity jako výchozí šablonu
3.	Jazyk: Kotlin
4.	Minimální verze Androidu: API 21 (Lollipop) nebo vyšší
5.	Klikneme na Finish a necháme projekt vygenerovat
## activity_main.xml
`<?xml version="1.0" encoding="utf-8"?><LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"><Button
        android:id="@+id/reset_button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Reset sušenek"
        android:textSize="20dp"
        android:layout_gravity="center"
        android:layout_margin="30dp"
        android:backgroundTint="#F44336"/><GridLayout
        android:id="@+id/calendar"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:columnCount="4"
        android:padding="16dp"
        android:background="@color/green">
    </GridLayout></LinearLayout>`

