# O projektu
Cílem projektu je vytvořit aplikaci, která dokáže spravovat recepty uživatele. Pod pojmem spravovat se skrývá přidávání, úprava, zobrazení a mazání receptů. Dále třízení receptů dle kategorií a řazení dle názvu.
Aplikace bude fungovat v android studiu na verzi kotlinu 2.0.21 a bude využívat ROOM databázi.

# 1. Založení a příprava projektu
## 1.1 Vytvoření projektu
Prvním krokem je založení nového projektu s názvem `MyApp017aSemestralniProjekt` a zvolení šablony **Empty Views Activity**.

## 1.2 Prvotní nastavení projektu
Vzhledem k tomu, že je projekt málokdy spustitelný hned po založení, je potřeba provést pár nutných akcí a zároveň je vhodné provést pár akcí, které usnadní následnou práci.
 
### 1.2.1 Nastavení `compileSdk`
Pro správné fungování aplikace změňte hodnotu `compileSdk` na nejnovější dostupnou verzi. Aktuálně je to verze **35**. Otevřete soubor `build.gradle.kts` a upravte část:
```
compileSdk = 35
```
### 1.2.3 Nastavení bindingu v `MainActivity.kt`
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

### 1.2.4 Změna verze kotlinu v `libs.versions.toml`
Pro správné fungování je nutné změnit verzi kotlinu na verzi 2.0.21, provede se tak v souboru `libs.versions.toml` a změní aby kotlin měl následující verzi:
```
kotlin = "2.0.21"
```

### 1.4.5 Úprava souboru `build.gradle.kts` na úrovni apliakce
V sekci `plugins{...}` přidat následující:
```
id("com.google.devtools.ksp")
```
Pro povolení funkce **View Binding** přidejte následující kód do sekce `android { ... }` :
```
buildFeatures {
    viewBinding = true
}
```
Pro správné fungování aplikace změňte hodnotu `compileSdk` na nejnovější dostupnou verzi. Aktuálně je to verze **35**. Otevřete soubor `build.gradle.kts` a upravte část:
```
compileSdk = 35
```
Nakonec je potřeba přidat pár řádků kódu do `dependencies {...}`:
```
    val room_version = "2.6.1"
    implementation("androidx.room:room-runtime:$room_version")
    // If this project uses any Kotlin source, use Kotlin Symbol Processing (KSP)
    // See [Add the KSP plugin to your project](https://developer.android.com/build/migrate-to-ksp#add-ksp)
    ksp("androidx.room:room-compiler:$room_version")
    // optional - Kotlin Extensions and Coroutines support for Room
    implementation("androidx.room:room-ktx:$room_version")
```

### 1.4.6 Úprava souboru `build.gradle.kts` na úrovni projektu
Zde je potřeba přidat pouze 1 řádek a to následující:
```
id("com.google.devtools.ksp") version "2.0.21-1.0.27" apply false
```

# 2 Návrh uživatelského rozhraní a vizuálních prvků
## 2.1 Soubor `drawable`
Zde budou zobrazeny všechny nově vytvořené obrázky. Vytvořte v tomto souboru vždy nový .xml soubor a pojmenujte ho stejně jako je název následujících podkapitol. Následně do něj vložte kód pod jednotlivými podkapitolami.

### 2.1.1 `baseline_add_box_24.xml`
Vektorový obrázek použitý pro přidávání nových receptů.
```
<vector xmlns:android="http://schemas.android.com/apk/res/android" android:height="24dp" android:tint="#27C1B0" android:viewportHeight="24" android:viewportWidth="24" android:width="24dp">

    <path android:fillColor="@android:color/white" android:pathData="M19,3L5,3c-1.11,0 -2,0.9 -2,2v14c0,1.1 0.89,2 2,2h14c1.1,0 2,-0.9 2,-2L21,5c0,-1.1 -0.9,-2 -2,-2zM17,13h-4v4h-2v-4L7,13v-2h4L11,7h2v4h4v2z"/>

</vector>
```

### 2.1.2 `baseline_delete_box_24.xml`
Vektorový obrázek použitý pro mazání receptů.
```
<vector xmlns:android="http://schemas.android.com/apk/res/android" android:height="24dp" android:tint="#F10721" android:viewportHeight="24" android:viewportWidth="24" android:width="24dp">

    <path android:fillColor="@android:color/white" android:pathData="M6,19c0,1.1 0.9,2 2,2h8c1.1,0 2,-0.9 2,-2V7H6v12zM19,4h-3.5l-1,-1h-5l-1,1H5v2h14V4z"/>

</vector>
```

### 2.1.3 `baseline_edit_box_24.xml`
Vektorový obrázek použitý pro úpravu receptů.
```
<vector xmlns:android="http://schemas.android.com/apk/res/android" android:height="24dp" android:tint="#9B07F1" android:viewportHeight="24" android:viewportWidth="24" android:width="24dp">

    <path android:fillColor="@android:color/white" android:pathData="M3,17.25V21h3.75L17.81,9.94l-3.75,-3.75L3,17.25zM20.71,7.04c0.39,-0.39 0.39,-1.02 0,-1.41l-2.34,-2.34c-0.39,-0.39 -1.02,-0.39 -1.41,0l-1.83,1.83 3.75,3.75 1.83,-1.83z"/>

</vector>
```

### 2.1.4`baseline_show_box_24.xml`
Vektorový obrázek použitý pro zobrazení receptů.
```
<?xml version="1.0" encoding="utf-8"?>
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:height="24dp"
    android:viewportHeight="24"
    android:viewportWidth="24"
    android:width="24dp"
    android:tint="#00AF07">

    <!-- Outer Eye Path -->
    <path
        android:fillColor="@android:color/white"
        android:pathData="M12,3C5.5,3 1,12 1,12s4.5,9 11,9 11,-9 11,-9 -4.5,-9 -11,-9zm0,15.5c-5,0 -9,-4.03 -9,-6.5s4,-6.5 9,-6.5 9,4.03 9,6.5 -4,6.5 -9,6.5z" />

    <!-- Inner Eye (Pupil) -->
    <path
        android:fillColor="@android:color/white"
        android:pathData="M12,9a3,3 0 1,1 0,6 3,3 0 0,1 0,-6z" />

</vector>
```

### 2.1.5 `custom_spinner_arrow.xml`
Vektorový obrázek použitý jako šipka pro spinner.
```
<?xml version="1.0" encoding="utf-8"?>
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="24dp"
    android:height="24dp"
    android:viewportWidth="24"
    android:viewportHeight="24">
    <path
        android:fillColor="#000000"
        android:pathData="M7 10l5 5 5-5z"/>
</vector>
```

### 2.1.6 `custom_spinner_background.xml`
Vektorový obrázek použitý jako pozadí pro spinner.
```
<?xml version="1.0" encoding="utf-8"?>
<layer-list xmlns:android="http://schemas.android.com/apk/res/android">
    <item>
        <shape android:shape="rectangle">
            <solid android:color="#FFFFFF" />
            <stroke android:width="1dp" android:color="#000000" />
        </shape>
    </item>
    <item
        android:gravity="end"
        android:right="8dp"
        android:drawable="@drawable/custom_spinner_arrow" />
</layer-list>
```

## 2.2 Soubor `values`
### 2.2.1 Přidání nových barev do souboru `colors.xml`
Nové barvy jsou následující:
```
    <color name="primaryColor">#6200EE</color>
    <color name="secondaryColor">#03DAC5</color>
    <color name="cardBackgroundColor">#FFFFFF</color>
    <color name="primaryTextColor">#000000</color>
    <color name="secondaryTextColor">#757575</color>
    <color name="background">#EEEBFF</color>
    <color name="ActionBar">#242424</color>
```
### 2.2.2 Přidání stringu do souboru `strings.xml`
Nový string pro název na action baru je následující:
```
    <string name="action_bar_title">Recepty</string>
```
### 2.2.3 Vytvoření nového stylu pro action bar
Pro vlastní vzhled action baru je možné upravit stávající, nebo vytvořit vlastní. Pro vytvoření vlastního si vytvořte nový .xml soubor s názvem `styles` ve složce `values` a vložte do něj následující kód:
```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="Theme.MyApp" parent="Theme.MaterialComponents.DayNight.DarkActionBar">
        <item name="colorPrimary">#6200EE</item> <!-- Action Bar color -->
        <item name="colorPrimaryVariant">#3700B3</item> <!-- Darker shade -->
        <item name="colorOnPrimary">#FFFFFF</item> <!-- Text color -->
    </style>
</resources>
```

## 2.3 Layouty a uživatelské rozhraní
### 2.3.1 Hlavní uživatelské rozhraní `activity_main.xml`
Zde je hlavní uživatelský prostor, kde se bude nacházet vyskakovací seznam pro volbu kategorií (spinner), tlačítko pro třízení podle názvu a hlavně seznam jednotlivých receptů.

Layout je rozdělen na 2 půlky, aby byl docílen pocit "rozdělení". Celý kód je zaobalen pomocí `<RelativeLayout`.
```
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
// pokračování kódu
```
Dále je horní část, ve které se nachází spinner a tlačítko:
```
    <RelativeLayout
        android:id="@+id/top_half_layout"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:background="@color/ActionBar"
        android:layout_alignParentTop="true">

        <!-- Spinner pro filtrování podle kategorie -->
        <Spinner
            android:id="@+id/spinnerFilterCategory"
            android:layout_width="match_parent"
            android:layout_height="40dp"
            android:layout_alignParentTop="true"

            android:layout_marginLeft="20dp"
            android:layout_marginTop="13dp"
            android:layout_marginRight="16dp"
            android:layout_marginBottom="16dp"
            android:background="@drawable/custom_spinner_background"
            android:popupBackground="@color/white"
            android:textColor="@color/black"
            android:layout_toStartOf="@+id/btnSortByName"/>

        <!-- Tlačítko pro řazení podle názvu -->
        <Button
            android:id="@+id/btnSortByName"
            android:layout_width="wrap_content"
            android:layout_height="45dp"
            android:layout_alignParentEnd="true"
            android:layout_marginRight="16dp"
            android:backgroundTint="@color/primaryColor"
            android:layout_marginTop="10dp"
            android:textSize="18dp"
            android:text="Řadit podle názvu" />

    </RelativeLayout>
```
V druhé části se nachází skrolovací seznam s jednotlivými položkami, tyto položky se následně vyplní náhledy receptů, pokud nějaké budou přidány uživatelem. Vzhledově bude vyplněno podle kapitoly 2.3.5.
```
    <!-- Replace RelativeLayout with NestedScrollView -->
    <androidx.core.widget.NestedScrollView
        android:id="@+id/bottom_part"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_below="@id/top_half_layout"
        android:layout_marginBottom="56dp"
        android:fillViewport="true"
        android:background="@color/background">

    <RelativeLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <!-- RecyclerView pro seznam poznámek -->
        <androidx.recyclerview.widget.RecyclerView
            android:id="@+id/recyclerView"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:padding="16dp" />

    </RelativeLayout>
</androidx.core.widget.NestedScrollView>
```
Nakonec ještě do spodní části přidáme tlačítko pro přidávání receptů:
```
    <!-- Floating Action Button remains outside the scroll -->
<com.google.android.material.floatingactionbutton.FloatingActionButton
android:id="@+id/fabAddNote"
android:layout_width="wrap_content"
android:layout_height="wrap_content"
android:layout_alignParentBottom="true"
android:layout_alignParentEnd="true"
android:layout_margin="16dp"
android:contentDescription="Přidat poznámku"
android:src="@drawable/baseline_add_box_24"
app:backgroundTint="@color/primaryColor"
app:tint="@color/white" />
</RelativeLayout>
```
### 2.3.2 Vyskakovací okno při přidávání receptu `dialog_add_note.xml`
### 2.3.4 Vyskakovací okno při zobrazení receptu `dialog_show_note.xml`
### 2.3.5 Vzhled náhledu receptu v seznamu `item_note.xml`


# Vytvoření databáze

# Logika aplikace


