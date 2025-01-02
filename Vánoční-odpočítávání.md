# Funkce aplikace
Aplikace velmi jednoduše zobrazuje odpočet do Vánoc a Nového roku. V následujících kapitolách je popsán postup, jak aplikaci vytvořit.

# 1 Založení a příprava projektu

Tato kapitola popisuje, jak připravit projekt s využitím **Linear Layout** v Android Studiu a nastavit binding pro snadnější práci s layouty.

---

## 1.1 Vytvoření projektu

Začněte vytvořením nového projektu v Android Studiu se šablonou **Empty Views Activity**.

---

## 1.2 Úprava souboru `build.gradle.kts`

### 1.2.1 Nastavení `compileSdk`

Pro správné fungování aplikace změňte hodnotu `compileSdk` na nejnovější dostupnou verzi. Aktuálně je to verze **35**. Otevřete soubor `build.gradle.kts` a upravte část:

```
compileSdk = 35
```

### 1.2.2 Příprava pro `binding`
Přidejte následující kód do sekce `android { ... }` v souboru `build.gradle.kts`:
```
buildFeatures {
    viewBinding = true
}
```
Tím povolíte funkci View Binding, která usnadní práci s uživatelským rozhraním.

---

## 1.3 Nastavení bindingu v `MainActivity.kt`
Do souboru `MainActivity.kt` přidejte následující import:
```
import com.example.myapp016avanocniappka.databinding.ActivityMainBinding
```
Tento import umožní přístup k automaticky generované třídě `ActivityMainBinding`, která odpovídá layoutu `activity_main.xml`.

Do třídy `class MainActivity : AppCompatActivity()` přidejte následující proměnnou pro binding:
```
private lateinit var binding: ActivityMainBinding
```
Do funkce `override fun onCreate(savedInstanceState: Bundle?)` přidejte následující část kódu pro nastavení view bindingu:
```
binding = ActivityMainBinding.inflate(layoutInflater)
setContentView(binding.root)
```

# 2 Připravení layoutu a vzhledu apliakce
## 2.1 Příprava hlavního layoutu `activity_main.xml`
### 2.1.1 Obecné nastavení layoutu
Zde je nastaveno, aby se všechny bloky zarovnávaly pod sebe a byly uprostřed.
```
android:orientation="vertical"
android:gravity="center"
android:padding="16dp"
android:background="@color/background_color"
```
### 2.1.2 Struktura layoutu
Vzhledem k tomu, že aplikace obsahuje pouze 4 řádky textu, je 4x přidán TextView. Řazení je vyřešeno v kapitole 2.1.1.
```
    <!-- Text pro Vánoční odpočet -->
    <TextView
        android:id="@+id/tv_christmas_label"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Do Vánoc zbývá:"
        android:textSize="18sp"
        android:layout_marginBottom="8dp"
        android:textColor="@color/secondary_text_color" />

    <!-- Vánoční odpočet -->
    <TextView
        android:id="@+id/tv_christmas_countdown"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="00 dní, 00 hodin, 00 minut"
        android:textSize="20sp"
        android:textStyle="bold"
        android:layout_marginBottom="24dp"
        android:textColor="@color/countdown_text_color" />

    <!-- Text pro Silvestrovský odpočet -->
    <TextView
        android:id="@+id/tv_new_year_label"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Do Silvestra zbývá:"
        android:textSize="18sp"
        android:layout_marginBottom="8dp"
        android:textColor="@color/secondary_text_color" />

    <!-- Silvestrovský odpočet -->
    <TextView
        android:id="@+id/tv_new_year_countdown"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="00 dní, 00 hodin, 00 minut"
        android:textSize="20sp"
        android:textStyle="bold"
        android:layout_marginBottom="24dp"
        android:textColor="@color/countdown_text_color" />
```
## 2.2 Příprava vlastního action baru `custom_action_bar.xml`
Pro přidání vlastního action je více postupů. Zde je ukázán jeden z nich.
V layout si vytvořte nový .xml soubor a pojmenujte ho `custom_action_bar`. Vložte do něj následující kód:
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:padding="10dp"
    android:background="@color/black"
    android:gravity="center_vertical">

    <!-- Christmas Tree Icon -->
    <ImageView
        android:id="@+id/christmasTreeIcon"
        android:layout_width="32dp"
        android:layout_height="32dp"
        android:src="@drawable/ic_christmas_tree"></ImageView>
<!--        android:contentDescription="@string/christmas_tree_icon" />-->

    <!-- Action Bar Title -->
    <TextView
        android:id="@+id/actionBarTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="10dp"
        android:text="Vanocni Appka"
        android:textColor="@android:color/white"
        android:textSize="20sp"
        android:textStyle="bold" />
</LinearLayout>
```
### 2.2.1 Zobrazení action baru 
V souboru themes.xml upravte kód následujícím způsobem:
```
<!-- res/values/styles.xml -->
<resources xmlns:tools="http://schemas.android.com/tools">
    <style name="Base.Theme.MyApp016aVanocniAppka" parent="Theme.Material3.DayNight">
        <!-- Customize your light theme here. -->
        <!-- <item name="colorPrimary">@color/my_light_primary</item> -->
    </style>

    <style name="Theme.MyApp016aVanocniAppka" parent="Base.Theme.MyApp016aVanocniAppka">
        <item name="actionBarStyle">@style/CustomActionBar</item>
    </style>

    <style name="CustomActionBar" parent="Widget.AppCompat.ActionBar">
        <item name="background">@color/green</item>
        <item name="titleTextStyle">@style/CustomActionBarTitle</item>
        <item name="displayOptions">showCustom</item>
        <item name="customNavigationLayout">@layout/custom_action_bar</item>
    </style>

    <style name="CustomActionBarTitle" parent="TextAppearance.AppCompat.Widget.ActionBar.Title">
        <item name="android:textColor">@android:color/white</item>
        <item name="android:textSize">20sp</item>
    </style>
</resources>
```
V souboru `MainActivity.kt` přidejte následující import:
```
import androidx.appcompat.app.ActionBar
```
V souboru `MainActivity.kt` ve funkci `override fun onCreate(savedInstanceState: Bundle?)` přidejte následující část kódu pro aktivaci action baru:
```
supportActionBar?.displayOptions = ActionBar.DISPLAY_SHOW_CUSTOM
supportActionBar?.setCustomView(R.layout.custom_action_bar)
```
## 2.3 Použité barvy a ikona stromečku
V rámci layoutu byly použity nové barvy, které nejsou nastaveny při založení projektu.
Přidané barvy:
```
<color name="green">#228B22</color>
<color name="background_color">#D6EAF8</color>
<!-- Primární text -->
<color name="primary_text_color">#FFFFFF</color>
<!-- Sekundární text -->
<color name="secondary_text_color">#228B22</color>
<!-- Text odpočtu -->
<color name="countdown_text_color">#C0392B</color>
<!-- Tlačítko - pozadí -->
<color name="button_background_color">#28B463</color>
<!-- Tlačítko - text -->
<color name="button_text_color">#FFFFFF</color>
```
Pro přidání ikony vytvořte v drawable nový .xml soubor, nazvěte ho `ic_christmas_tree` a vložte do něj následující kód:
```
    <?xml version="1.0" encoding="utf-8"?>
    <vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="200dp"
    android:height="300dp"
    android:viewportWidth="100"
    android:viewportHeight="150">

    <!-- Tree trunk -->
    <path
        android:fillColor="#8B4513"
        android:pathData="M40,120 H60 V150 H40 Z" />

    <!-- Bottom triangle (biggest layer) -->
    <path
        android:fillColor="#228B22"
        android:pathData="M10,120 L50,50 L90,120 Z" />

    <!-- Middle triangle -->
    <path
        android:fillColor="#228B22"
        android:pathData="M20,90 L50,30 L80,90 Z" />

    <!-- Top triangle -->
    <path
        android:fillColor="#228B22"
        android:pathData="M30,60 L50,10 L70,60 Z" />

    <!-- Star -->
    <path
        android:fillColor="#FFD700"
        android:pathData="M50,10 L52,15 L57,15 L53,18 L55,23 L50,20 L45,23 L47,18 L43,15 L48,15 Z" />

    <!-- Decorations -->
    <path
        android:fillColor="#FF0000"
        android:pathData="M30,110 A3,3 0 1,0 33,110 A3,3 0 1,0 30,110" />
    <path
        android:fillColor="#0000FF"
        android:pathData="M70,110 A3,3 0 1,0 73,110 A3,3 0 1,0 70,110" />
    <path
        android:fillColor="#FFFF00"
        android:pathData="M50,80 A3,3 0 1,0 53,80 A3,3 0 1,0 50,80" />
    <path
        android:fillColor="#FF00FF"
        android:pathData="M40,50 A3,3 0 1,0 43,50 A3,3 0 1,0 40,50" />
    <path
        android:fillColor="#00FFFF"
        android:pathData="M60,50 A3,3 0 1,0 63,50 A3,3 0 1,0 60,50" />
</vector>
```

# 3 Logika aplikace
## 3.1 Přidání importů a proměnných
Přidání zbylých importů:
```
import android.os.Handler
import android.os.Looper
import java.util.Calendar
import java.util.Locale
```
Založení nových proměnných:
```
private val handler = Handler(Looper.getMainLooper())
private val updateInterval: Long = 1000 // 1 sekunda
```
## 3.2 Přidání funkcí
Funkce pro započtení počítání:
```
    private fun startCountdown() {
        handler.post(object : Runnable {
            override fun run() {
                updateCountdowns()
                handler.postDelayed(this, updateInterval)
            }
        }
        )
    }
```
Ve funkci `override fun onCreate(savedInstanceState: Bundle?)` zavolat funkci pro započtení čítání:
```
startCountdown()
```
Funkce pro aktualizaci čítání:
```
        private fun updateCountdowns() {
        // Aktuální datum a čas
        val currentTime = Calendar.getInstance()

        // Cílové datum pro Vánoce (25. prosince)
        val christmasTime = Calendar.getInstance().apply {
            set(currentTime.get(Calendar.YEAR), Calendar.DECEMBER, 24, 0, 0, 0)
        }
        if (currentTime.after(christmasTime)) {
            christmasTime.add(Calendar.YEAR, 1) // Pokud jsou Vánoce už pryč, nastav na příští rok
        }

        // Cílové datum pro Silvestra (31. prosince)
        val newYearTime = Calendar.getInstance().apply {
            set(currentTime.get(Calendar.YEAR), Calendar.DECEMBER, 31, 23, 59, 59)
        }
        if (currentTime.after(newYearTime)) {
            newYearTime.add(Calendar.YEAR, 1) // Pokud je Silvestr už pryč, nastav na příští rok
        }

        // Odpočty
        val christmasCountdown = calculateTimeDifference(currentTime, christmasTime)
        val newYearCountdown = calculateTimeDifference(currentTime, newYearTime)

        // Aktualizace UI
        binding.tvChristmasCountdown.text = christmasCountdown
        binding.tvNewYearCountdown.text = newYearCountdown
    }
```
Funkce pro spočtení rozdílu času:
```
    private fun calculateTimeDifference(from: Calendar, to: Calendar): String {
        val diffMillis = to.timeInMillis - from.timeInMillis

        val days = diffMillis / (24 * 60 * 60 * 1000)
        val hours = (diffMillis / (60 * 60 * 1000)) % 24
        val minutes = (diffMillis / (60 * 1000)) % 60
        val seconds = (diffMillis / 1000) % 60

        return String.format(Locale.getDefault(), "%02d dní, %02d hodin, %02d minut, %02d sekund", days, hours, minutes, seconds)
    }
```
## 3.3 Revize celého kódu v `ActivityMain.kt`
```
package com.example.myapp016avanocniappka

//import android.os.Bundle
//import androidx.activity.enableEdgeToEdge
//import androidx.appcompat.app.AppCompatActivity
//import androidx.core.view.ViewCompat
//import androidx.core.view.WindowInsetsCompat
//import com.example.myapp016avanocniappka.databinding.ActivityMainBinding
//
//class MainActivity : AppCompatActivity() {
//    private lateinit var binding: ActivityMainBinding
//
//    override fun onCreate(savedInstanceState: Bundle?) {
//        super.onCreate(savedInstanceState)
//        binding = ActivityMainBinding.inflate(layoutInflater)
//        setContentView(binding.root)
//    }
//}

import android.os.Bundle
import android.os.Handler
import android.os.Looper
import androidx.appcompat.app.ActionBar
import androidx.appcompat.app.AppCompatActivity
import com.example.myapp016avanocniappka.databinding.ActivityMainBinding
import java.text.SimpleDateFormat
import java.util.Calendar
import java.util.Locale

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    private val handler = Handler(Looper.getMainLooper())
    private val updateInterval: Long = 1000 // 1 sekunda

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Nastavení View Bindingu
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Set up the custom action bar
        supportActionBar?.displayOptions = ActionBar.DISPLAY_SHOW_CUSTOM
        supportActionBar?.setCustomView(R.layout.custom_action_bar)

        // Spuštění odpočítávání
        startCountdown()

        // Nastavení tlačítka pro obnovení
//        binding.btnRefresh.setOnClickListener {
//            startCountdown()
//        }
    }

    private fun startCountdown() {
        handler.post(object : Runnable {
            override fun run() {
                updateCountdowns()
                handler.postDelayed(this, updateInterval)
            }
        }
        )
    }

    private fun updateCountdowns() {
        // Aktuální datum a čas
        val currentTime = Calendar.getInstance()

        // Cílové datum pro Vánoce (25. prosince)
        val christmasTime = Calendar.getInstance().apply {
            set(currentTime.get(Calendar.YEAR), Calendar.DECEMBER, 24, 0, 0, 0)
        }
        if (currentTime.after(christmasTime)) {
            christmasTime.add(Calendar.YEAR, 1) // Pokud jsou Vánoce už pryč, nastav na příští rok
        }

        // Cílové datum pro Silvestra (31. prosince)
        val newYearTime = Calendar.getInstance().apply {
            set(currentTime.get(Calendar.YEAR), Calendar.DECEMBER, 31, 23, 59, 59)
        }
        if (currentTime.after(newYearTime)) {
            newYearTime.add(Calendar.YEAR, 1) // Pokud je Silvestr už pryč, nastav na příští rok
        }

        // Odpočty
        val christmasCountdown = calculateTimeDifference(currentTime, christmasTime)
        val newYearCountdown = calculateTimeDifference(currentTime, newYearTime)

        // Aktualizace UI
        binding.tvChristmasCountdown.text = christmasCountdown
        binding.tvNewYearCountdown.text = newYearCountdown
    }

    private fun calculateTimeDifference(from: Calendar, to: Calendar): String {
        val diffMillis = to.timeInMillis - from.timeInMillis

        val days = diffMillis / (24 * 60 * 60 * 1000)
        val hours = (diffMillis / (60 * 60 * 1000)) % 24
        val minutes = (diffMillis / (60 * 1000)) % 60
        val seconds = (diffMillis / 1000) % 60

        return String.format(Locale.getDefault(), "%02d dní, %02d hodin, %02d minut, %02d sekund", days, hours, minutes, seconds)
    }

    override fun onDestroy() {
        super.onDestroy()
        handler.removeCallbacksAndMessages(null) // Zastavení handleru při zničení aktivity
    }
}
```