- Tento návod popisuje krok za krokem, jak byla vytvořena aplikace MyApp14ChristmasApp v Android Studiu pomocí Kotlinu a XML pro uživatelské rozhraní
- Aplikace obsahuje:
1. interaktivní adventní kalendář s 24 políčky 
2. vybrání dobroty na ten den, po kliknutí na "Dík, dám si!" číslo zmizí a zobrazí se pomlčka 
3. po snědení 24 políček (pokud se půjde postupně) zobrazí se 24.12 text „🎁 Veselé Vánoce!“
4. víme jak to s kalendáři chodí, takže si ho lze resetovat a užívat si virtuální otevření znova a znova
5. pokud jsme sociální maniaci, udělá nám radost že toto lze sdílet i na sítě 
6. tlačítko na noční režim 
# Vytvoření projektu v android studiu 
1. Otevřeme Android Studio a vytvoříme nový projekt s názvem MyApp14ChristmasApp
2. Vybereme Empty Views Activity jako výchozí šablonu
3. Jazyk: Kotlin
4. Minimální verze Androidu: API 21 (Lollipop) nebo vyšší
5. Klikneme na Finish a necháme projekt vygenerovat
6. po otevření musíme změnit compileSdk na 35 
## activity_main.xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center_horizontal">

    <!-- Přepínač pro tmavý režim -->
    <Switch
        android:id="@+id/theme_switch"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Nechci se na to koukat za světla"
        android:layout_margin="16dp"/>

    <!-- Řádek pro tlačítka Reset a Sdílet -->
    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:layout_margin="10dp">

        <!-- Tlačítko Reset -->
        <Button
            android:id="@+id/reset_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Reset sušenek"
            android:textSize="20sp"
            android:backgroundTint="#F44336"
            android:layout_marginEnd="10dp"/>

        <!-- Tlačítko Sdílet -->
        <Button
            android:id="@+id/share_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Sdílet score sušenek"
            android:backgroundTint="#4CAF50"/>
    </LinearLayout>

    <!-- Adventní kalendář -->
    <GridLayout
        android:id="@+id/calendar"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:columnCount="4"
        android:padding="16dp"
        android:background="@color/green"/>

</LinearLayout>

## toast.xml vzhled 

 <?xml version="1.0" encoding="utf-8"?>
 <LinearLayout
     xmlns:android="http://schemas.android.com/apk/res/android"
     android:layout_width="wrap_content"
     android:layout_height="wrap_content"
     android:orientation="horizontal"
     android:padding="10dp"
     android:background="@drawable/toast_background">

     <TextView
         android:id="@+id/toast_text"
         android:layout_width="wrap_content"
         android:layout_height="wrap_content"
         android:textColor="@android:color/white"
         android:textSize="16sp"/>
 </LinearLayout>

# Vytvořené hlavní logiky v MainActivity.kt 
- v onCreate nastavíme `setContentView` a přiřadíme správné proměnné k layoutu (`val` - dál se nemění, `var` - plánujeme že se bude měnit)

    > override fun onCreate(savedInstanceState: Bundle?) {
>         super.onCreate(savedInstanceState)
>         setContentView(R.layout.activity_main)

>         val sharedPreferences = getSharedPreferences("AdventCalendarPrefs", Context.MODE_PRIVATE)
>         val editor = sharedPreferences.edit()

>         val calendarLayout = findViewById<GridLayout>(R.id.calendar)
>         val resetButton = findViewById<Button>(R.id.reset_button)
>         val shareButton = findViewById<Button>(R.id.share_button)
>         val themeSwitch = findViewById<Switch>(R.id.theme_switch)

- následně vytvoříme logiku pro 24 adventních políček 

> fun createCalendar() {
>             calendarLayout.removeAllViews() // Vyčištění kalendáře
>             for (day in 1..24) {
>                 val dayView = FrameLayout(this).apply {
>                     setBackgroundColor(Color.parseColor("#006400")) // Tmavě zelená
>                     layoutParams = GridLayout.LayoutParams().apply {
>                         width = 200
>                         height = 200
>                         setMargins(25, 8, 8, 8)
>                     }
>                 }

>                 val dayTextView = TextView(this).apply {
>                     text = day.toString()
>                     setTextColor(Color.WHITE)
>                     textSize = 18f
>                     gravity = Gravity.CENTER
>                     layoutParams = FrameLayout.LayoutParams(
>                         FrameLayout.LayoutParams.MATCH_PARENT,
>                         FrameLayout.LayoutParams.MATCH_PARENT
>                     )
>                 }

>                 val state = sharedPreferences.getString("day_$day", "closed")
>                 when (state) {
>                     "open" -> {
>                         dayTextView.text = "" // Číslo zmizí
>                     }
>                     "eaten" -> {
>                         dayTextView.text = "-" // Po snědení se zobrazí pomlčka
>                     }
>                 }
- jako další je důležité přidat setOnClickListener - který nám změní stav políčka a zobrazí se pomlčka či právě text „🎁 Veselé Vánoce!“

                dayView.setOnClickListener {
                    val currentState = sharedPreferences.getString("day_$day", "closed")
                    val eatenCount = countEatenDays(sharedPreferences)

                    when (currentState) {
                        "closed" -> {
                            Snackbar.make(calendarLayout, "Otevřel jsi $day. políčko.", Snackbar.LENGTH_INDEFINITE)
                                .setAction("Sním to!") {
                                    editor.putString("day_$day", "eaten").apply()

                                    dayTextView.animate().alpha(0f).setDuration(500).withEndAction {
                                        if (eatenCount + 1 == 24) {
                                            dayTextView.text = "🎁 Veselé Vánoce!"
                                        } else {
                                            dayTextView.text = "-"
                                        }
                                        dayTextView.animate().alpha(1f).setDuration(500).start()
                                    }.start()
                                }.show()
                        }
                    }
                }

- jelikož máme v nabídce tlačítko reset a sdílení, musíme přidat logiku i pro ně 

        resetButton.setOnClickListener {
            editor.clear().apply() // Vymazání dat v SharedPreferences
            createCalendar() // Vytvoření nového kalendáře
            Toast.makeText(this, "Kalendář byl resetován!", Toast.LENGTH_SHORT).show()
        }

        shareButton.setOnClickListener {
            val eatenCount = countEatenDays(sharedPreferences)
            val remainingDays = 24 - eatenCount

            val intent = Intent(Intent.ACTION_SEND).apply {
                type = "text/plain"
                putExtra(Intent.EXTRA_TEXT, "Snědl jsem už $eatenCount políček v mém adventním kalendáři! Zbývá mi ještě $remainingDays dní do Vánoc. 🎄✨")
            }
            startActivity(Intent.createChooser(intent, "Sdílet přes:"))
        }
- jako poslední jsem se pustila do tmavého režimu, bohužel u tohoto mi výsledný efekt nevyšel jak jsem plánovala ale jsem ráda že aspoň část pozadí se mění 

        val isDarkMode = sharedPreferences.getBoolean("dark_mode", false)
        themeSwitch.isChecked = isDarkMode
        calendarLayout.setBackgroundColor(if (isDarkMode) Color.BLACK else Color.WHITE)

        themeSwitch.setOnCheckedChangeListener { _, isChecked ->
            if (isChecked) {
                calendarLayout.setBackgroundColor(Color.BLACK)
                editor.putBoolean("dark_mode", true)
            } else {
                calendarLayout.setBackgroundColor(Color.WHITE)
                editor.putBoolean("dark_mode", false)
            }
            editor.apply()
        }

