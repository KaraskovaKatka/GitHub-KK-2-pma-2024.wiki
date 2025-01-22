# TOAST
* krátká zpráva zobrazující se na obrazovce bez interakce
* Implementovali jsme vlastní přizpůsobený Toast s ikonou
* Text, pozadí a vzhled Toastu jsme upravili pomocí vlastního layoutu
`Toast.makeText(this, "Toto je standardní Toast", Toast.LENGTH_SHORT).show()`
* Použili jsme vlastní layout (custom_toast.xml) pro přizpůsobení vzhledu 
> `val inflater = layoutInflater
> val layout = inflater.inflate(
>     R.layout.custom_toast,
>     findViewById(R.id.custom_toast_container)
> )
> val text: TextView = layout.findViewById(R.id.toast_text)
> val image: ImageView = layout.findViewById(R.id.toast_icon)
> text.text = "Vlastní Toast"
> image.setImageResource(R.drawable.ic_toast_icon)
> val toast = Toast(applicationContext)
> toast.view = layout
> toast.show()`

# SNACKBAR
* informační zpráva s možností přidat interaktivní tlačítko
* Základní Snackbar, který zobrazuje zprávu na spodní části obrazovky
* Snackbar s akcí, kde tlačítko „Zavřít“ spustí Toast
`Snackbar.make(binding.root, "Toto je jednoduchý Snackbar", Snackbar.LENGTH_LONG).show()`
* snackbar s akcí 
> `Snackbar.make(binding.root, "Toto je Snackbar s akcí", Snackbar.LENGTH_LONG)
>     .setAction("Zavřít") {
>         Toast.makeText(this, "Akce provedena", Toast.LENGTH_SHORT).show()
>     }
>     .show()`