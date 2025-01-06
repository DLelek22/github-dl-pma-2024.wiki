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
V souboru `layout` vytvořte nový .xml soubor nazvaný `dialog_add_note`. Tento layout bude sloužit jako vyskakovací okno pro přidávání nových receptů. Vložte do něj následující kód:
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="16dp">
    <!-- Label pro Spinner -->
    <TextView
        android:id="@+id/labelCategory"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Kategorie"
        android:textSize="14sp"
        android:textColor="@color/primaryTextColor"
        android:layout_marginTop="12dp" />

    <!-- Spinner pro výběr kategorie -->
    <Spinner
        android:id="@+id/spinnerCategory"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="4dp"
        android:spinnerMode="dropdown" />

    <EditText
        android:id="@+id/editTextTitle"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Název pokrmu" />

    <EditText
        android:id="@+id/editTextContent"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Ingredience"
        android:layout_marginTop="8dp" />

    <EditText
        android:id="@+id/editTextRecipe"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Ingredience"
        android:layout_marginTop="8dp" />
</LinearLayout>
```

### 2.3.4 Vyskakovací okno při zobrazení receptu `dialog_show_note.xml`
V souboru `layout` vytvořte nový .xml soubor nazvaný `dialog_show_note`.Toto vyskakovací okno pro zobrazení bude vypadat podobně jako `dialog_add_note`, s menším rozdílem, že zde nebude uživateli umožněno zadávat text. Pole jsou navíc i lehce zpřeházena pro lepší přehlednost. Vložte následující kód do nově vytvořeného souboru:
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:id="@+id/spinnerCategory"
        android:layout_width="match_parent"
        android:hint="Kategorie"
        android:layout_height="wrap_content"
        android:layout_marginTop="4dp"
        android:spinnerMode="dropdown"
        android:textColor="@color/black"/>

<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal">

    <TextView
        android:id="@+id/tvIngredience"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Ingredience"
        android:layout_weight="2"
        android:layout_marginTop="8dp" />

    <TextView
        android:id="@+id/tvRecept"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Postup přípravy"
        android:layout_weight="1"
        android:layout_marginTop="8dp" />
</LinearLayout>
</LinearLayout>
```
### 2.3.5 Vzhled náhledu receptu v seznamu `item_note.xml`
V souboru `layout` vytvořte nový .xml soubor nazvaný `item_note`. Tento layout bude sloužit jako pole, kterým se vyplní seznam receptů v hlavním layoutu `activity_main.xml`. Vložte do vytvořeného souboru následující kód:
```
<?xml version="1.0" encoding="utf-8"?>
<com.google.android.material.card.MaterialCardView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_marginVertical="8dp"
    android:padding="16dp"
    app:cardElevation="4dp"
    app:cardBackgroundColor="@color/cardBackgroundColor">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="10dp">

        <TextView
            android:id="@+id/note_category"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Kategorie"
            android:textColor="@color/secondaryTextColor"
            android:textSize="12sp"
            android:layout_marginTop="4dp" />

        <TextView
            android:id="@+id/note_title"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Název Poznámky"
            android:textColor="@color/primaryTextColor"
            android:textSize="18sp"
            android:textStyle="bold" />
        <TextView
            android:id="@+id/note_content_preview"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Úryvek obsahu ingrediencí"
            android:maxLines="2"
            android:ellipsize="end"
            android:textColor="@color/secondaryTextColor"
            android:textSize="14sp"
            android:layout_marginTop="4dp" />

        <TextView
            android:id="@+id/note_recipe_preview"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Úryvek obsahu receptu"
            android:maxLines="2"
            android:ellipsize="end"
            android:textColor="@color/secondaryTextColor"
            android:textSize="14sp"
            android:layout_marginTop="4dp" />

    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:gravity="right">
        <!-- Ikonka pro editaci -->
        <ImageView
            android:id="@+id/icon_show"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:padding="8dp"
            android:src="@drawable/baseline_show_24"
            android:contentDescription="Zobrazit recept" />
        <!-- Ikonka pro editaci -->
        <ImageView
            android:id="@+id/icon_edit"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:padding="8dp"
            android:src="@drawable/baseline_edit_24"
            android:contentDescription="Upravit recept" />
        <!-- Ikonka pro mazání -->
        <ImageView
            android:id="@+id/icon_delete"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:padding="8dp"
            android:src="@drawable/baseline_delete_24"
            android:contentDescription="Smazat recept" />
    </LinearLayout>

</com.google.android.material.card.MaterialCardView>
```

# 3 Vytvoření ROOM databáze
Room je knihovna pro práci s relačními databázemi v Android aplikacích, která je součástí Android Jetpack. Poskytuje snadný způsob, jak ukládat a spravovat strukturovaná data, a zároveň zajišťuje kompatibilitu s SQL dotazy. Vytvoření Room databáze zahrnuje definování entit, přístupových objektů (DAO) a databázové třídy, což umožňuje efektivní manipulaci s daty a jejich uchování i po zavření aplikace.

**!!! Na úrovni `MainActivity.kt` založte nový soubor: New -> Kotlin Class/File. Postupně vytvořte stejným způsobem následující soubory:**
Category, CategoryDao, Note, NoteAdapter, NoteDao, NoteHubDatabase, NoteHubDatabaseInstance, NoteTagCrossRef, NoteTagDao, Tag, TagDao

## 3.1 Entity
Entity jsou základní třídy, které definují strukturu tabulek v databázi. Každá entita reprezentuje jednu tabulku s definovanými sloupci a primárními klíči.
### 3.1.1 `Category`
Reprezentuje tabulku "Kategorie" v databázi. Obsahuje sloupce (atributy), které popisují jednotlivé kategorie poznámek, např. id, name.
Kompletní kód:
```
package com.example.myapp017asemestralniprojekt

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "category_table")

data class Category(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,  // Automaticky generované ID kategorie
    val name: String  // Název kategorie
)
```
### 3.1.2 `Note`
Reprezentuje tabulku "Poznámky". Obsahuje informace o poznámkách, jako je id, title, content, a případně odkaz na kategorii.
Kompletní kód:
```
package com.example.myapp017asemestralniprojekt

import android.icu.text.CaseMap.Title
import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "note_table")

data class Note(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,  // ID poznámky, automaticky generované
    val title: String,  // Název poznámky
    val content: String,  // Obsah poznámky
    val categoryId: Int? = null,  // Volitelný odkaz na kategorii
    val recipe: String //Recept
)

```

### 3.1.3 `Tag`
Reprezentuje tabulku "Štítky". Obsahuje atributy jako id a name pro správu štítků, které lze přiřadit poznámkám.
Kompletní kód:
```
package com.example.myapp017asemestralniprojekt

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "tag_table")
data class Tag(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,  // Automaticky generované ID štítku
    val name: String  // Název štítku
)
```
### 3.1.4 `NoteTagCrossRef`
Slouží jako spojovací tabulka pro mnoho-na-mnoho vztah mezi tabulkami Note a Tag.
Kompletní kód:
```
package com.example.myapp017asemestralniprojekt

import androidx.room.Entity

@Entity(tableName = "note_tag_cross_ref", primaryKeys = ["noteId", "tagId"])

data class NoteTagCrossRef(
    val noteId: Int,  // ID poznámky
    val tagId: Int    // ID štítku
)
```

## 3.2 DAO (Data Acess Object)
DAO (Data Access Object) poskytuje metody pro komunikaci mezi aplikací a databází. Umožňuje snadno provádět operace CRUD (Create, Read, Update, Delete) nad konkrétními tabulkami.
### 3.2.1 `CategoryDao`
Obsahuje metody pro práci s tabulkou Category, jako je vkládání, mazání nebo dotazy na všechny kategorie.
Kompletní kód:
```
package com.example.myapp017asemestralniprojekt


import androidx.room.Dao
import androidx.room.Insert
import androidx.room.Query
import androidx.room.Update
import androidx.room.Delete
import kotlinx.coroutines.flow.Flow

@Dao
interface CategoryDao {

    // Vloží novou kategorii do databáze
    @Insert
    suspend fun insert(category: Category)

    // Aktualizuje existující kategorii
    @Update
    suspend fun update(category: Category)

    // Smaže zadanou kategorii
    @Delete
    suspend fun delete(category: Category)

    // Načte všechny kategorie a vrátí je jako Flow
    @Query("SELECT * FROM category_table ORDER BY name ASC")
    fun getAllCategories(): Flow<List<Category>>

    // Najde kategorii podle jejího názvu
    @Query("SELECT * FROM category_table WHERE name = :name LIMIT 1")
    suspend fun getCategoryByName(name: String): Category?

    // Najde kategorii podle ID
    @Query("SELECT * FROM category_table WHERE id = :categoryId LIMIT 1")
    suspend fun getCategoryById(categoryId: Int): Category?

}
```
### 3.2.2 `NoteDao`
Poskytuje metody pro práci s tabulkou Note, jako je vkládání poznámek, aktualizace, mazání nebo hledání podle názvu.
Kompletní kód:
```
package com.example.myapp017asemestralniprojekt

import androidx.room.Dao
import androidx.room.Delete
import androidx.room.Insert
import androidx.room.Query
import androidx.room.Update
import kotlinx.coroutines.flow.Flow


@Dao
interface NoteDao {

    // Vloží novou poznámku do databáze
    @Insert
    suspend fun insert(note: Note)

    // Aktualizuje existující poznámku
    @Update
    suspend fun update(note: Note)

    // Smaže zadanou poznámku
    @Delete
    suspend fun delete(note: Note)

    // Načte všechny poznámky a vrátí je jako Flow, které umožňuje pozorování změn
    @Query("SELECT * FROM note_table ORDER BY id DESC")
    fun getAllNotes(): Flow<List<Note>>

    @Query("SELECT * FROM note_table WHERE categoryId = :categoryId")
    fun getNotesByCategoryId(categoryId: Int): Flow<List<Note>>

}
```
### 3.2.3 `TagDao`
Umožňuje správu tabulky Tag, např. přidání nových štítků nebo vyhledávání existujících.
Kompletní kód:
```
package com.example.myapp017asemestralniprojekt

import androidx.room.Dao
import androidx.room.Insert
import androidx.room.Query
import androidx.room.Update
import androidx.room.Delete
import kotlinx.coroutines.flow.Flow

@Dao
interface TagDao {

    // Vloží nový štítek do databáze
    @Insert
    suspend fun insert(tag: Tag)

    // Aktualizuje existující štítek
    @Update
    suspend fun update(tag: Tag)

    // Smaže zadaný štítek
    @Delete
    suspend fun delete(tag: Tag)

    // Načte všechny štítky a vrátí je jako Flow
    @Query("SELECT * FROM tag_table ORDER BY name ASC")
    fun getAllTags(): Flow<List<Tag>>
}
```
### 3.2.4 `NoteTagDao`
Obsahuje metody pro práci se spojovací tabulkou NoteTagCrossRef, což umožňuje přiřazovat štítky k poznámkám a naopak.
Kompletní kód:
```
package com.example.myapp017asemestralniprojekt
import androidx.room.Dao
import androidx.room.Insert
import androidx.room.Query
import androidx.room.Transaction
import kotlinx.coroutines.flow.Flow
@Dao
interface NoteTagDao {
    // Vloží vazbu mezi poznámkou a štítkem
    @Insert
    suspend fun insert(noteTagCrossRef: NoteTagCrossRef)
    // Načte všechny štítky přidružené k určité poznámce
    @Transaction
    @Query("SELECT * FROM tag_table INNER JOIN note_tag_cross_ref ON tag_table.id = note_tag_cross_ref.tagId WHERE note_tag_cross_ref.noteId = :noteId")
    fun getTagsForNote(noteId: Int): Flow<List<Tag>>
    // Načte všechny poznámky přidružené k určitému štítku
    @Transaction
    @Query("SELECT * FROM note_table INNER JOIN note_tag_cross_ref ON note_table.id = note_tag_cross_ref.noteId WHERE note_tag_cross_ref.tagId = :tagId")
    fun getNotesForTag(tagId: Int): Flow<List<Note>>
}
```

## 3.3 Databáze
Hlavní třída databáze slouží jako centrální bod pro všechny entity a DAO. Pro správu její instance se obvykle používá návrhový vzor Singleton.
### 3.3.1 `NoteHubDatabase`
Hlavní třída databáze, která spojuje všechny entity a DAO. Je anotovaná jako @Database a definuje přístupové objekty pro všechny tabulky.
Kompletní kód:
```
package com.example.myapp017asemestralniprojekt

import androidx.room.Database
import androidx.room.RoomDatabase

//@Database(
//    entities = [Note::class, Category::class, Tag::class, NoteTagCrossRef::class],
//    version = 1,
//    exportSchema = false
//)
@Database(
    entities = [Note::class, Category::class, Tag::class, NoteTagCrossRef::class],
    version = 2, // Updated version number
    exportSchema = false
    )

abstract class NoteHubDatabase : RoomDatabase() {

    abstract fun noteDao(): NoteDao
    abstract fun categoryDao(): CategoryDao
    abstract fun tagDao(): TagDao
    abstract fun noteTagDao(): NoteTagDao
    
}

```
### 3.3.2 `NoteHubDatabaseInstance`
Singleton třída pro správu instance databáze. Zajišťuje, že aplikace používá pouze jednu instanci databáze, což je efektivní a bezpečné.
Kompletní kód:
```
package com.example.myapp017asemestralniprojekt

import android.content.Context
import androidx.room.Room
import androidx.room.migration.Migration
import androidx.sqlite.db.SupportSQLiteDatabase

object NoteHubDatabaseInstance {

    // Lazy inicializace instance databáze
    @Volatile
    private var INSTANCE: NoteHubDatabase? = null
    private val MIGRATION_1_2 = object : Migration(1, 2) {
        override fun migrate(database: SupportSQLiteDatabase) {
            // Add the new column "recipe" to the table
            database.execSQL("ALTER TABLE note_table ADD COLUMN recipe TEXT NOT NULL DEFAULT ''")
        }
    }

    // Funkce pro získání instance databáze
    fun getDatabase(context: Context): NoteHubDatabase {
        // Pokud je instance null, inicializuje ji
        return INSTANCE ?: synchronized(this) {
            val instance = Room.databaseBuilder(
                context.applicationContext,
                NoteHubDatabase::class.java,
                "notehub_database"
            )   .addMigrations(MIGRATION_1_2) // Add the migration here
                .build()
            INSTANCE = instance
            instance
        }
    }

}


```

## 3.4 Adaptér
Adaptér zprostředkovává data z databáze do uživatelského rozhraní, což usnadňuje práci s velkým množstvím dat v seznamových komponentách, jako je RecyclerView.
### 3.4.1 `NoteAdapter`
Slouží jako most mezi daty (poznámkami) a uživatelským rozhraním. Zajišťuje zobrazení poznámek v komponentách jako je RecyclerView.
Kompletní kód:
```
package com.example.myapp017asemestralniprojekt

import android.view.LayoutInflater
import android.view.ViewGroup
import androidx.appcompat.app.AlertDialog
import androidx.lifecycle.LifecycleCoroutineScope
import androidx.recyclerview.widget.RecyclerView
import com.example.myapp017asemestralniprojekt.databinding.ItemNoteBinding
import kotlinx.coroutines.launch

class NoteAdapter(
    private val notes: List<Note>,
    private val onDeleteClick: (Note) -> Unit,  // Funkce pro mazání poznámky
    private val onEditClick: (Note) -> Unit,    // Funkce pro editaci poznámky
    private val onShowClick: (Note) -> Unit,    // Funkce pro zobrazení poznámky
    private val lifecycleScope: LifecycleCoroutineScope,  // Přidán lifecycleScope
    private val database: NoteHubDatabase  // Přidána instance databáze
) : RecyclerView.Adapter<NoteAdapter.NoteViewHolder>() {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): NoteViewHolder {
        val binding = ItemNoteBinding.inflate(LayoutInflater.from(parent.context), parent, false)
        return NoteViewHolder(binding)
    }

    override fun getItemCount() = notes.size

    override fun onBindViewHolder(holder: NoteViewHolder, position: Int) {
        val note = notes[position]
        holder.bind(note)
    }

    inner class NoteViewHolder(private val binding: ItemNoteBinding) : RecyclerView.ViewHolder(binding.root) {

        fun bind(note: Note) {
            binding.noteTitle.text = note.title
            binding.noteContentPreview.text = note.content
            binding.noteRecipePreview.text = note.recipe

            // Ověření, zda categoryId není null
            val categoryId = note.categoryId
            if (categoryId != null) {
                lifecycleScope.launch {
                    val category = database.categoryDao().getCategoryById(categoryId)
                    if (category != null) {
                        binding.noteCategory.text = category.name  // Zobrazíme název kategorie
                    } else {
                        binding.noteCategory.text = "Neznámá kategorie"
                    }
                }
            } else {
                binding.noteCategory.text = "Bez kategorie"  // Pokud není přiřazena žádná kategorie
            }

            // Kliknutí na ikonu pro mazání
            binding.iconDelete.setOnClickListener {
                AlertDialog.Builder(itemView.context)
                    .setTitle("Smazat recept")
                    .setMessage("Opravdu chcete tento recept smazat?")
                    .setPositiveButton("Ano") { _, _ ->
                        onDeleteClick(note)  // Vyvolání funkce pro mazání poznámky
                    }
                    .setNegativeButton("Ne", null)
                    .show()
            }

            // Kliknutí na ikonu pro editaci
            binding.iconEdit.setOnClickListener {
                onEditClick(note)  // Vyvolání funkce pro editaci poznámky
            }

            binding.iconShow.setOnClickListener {
                onShowClick(note)  // Vyvolání funkce pro zobrazení poznámky
            }


        }
    }
}
```

# 4 Logika aplikace
Hlavní logika bude ležet uvnitř souboru `MainActivity.kt`.
## 4.1 Importy a proměnné
### 4.1.1 Všechny improty
Zde jsou vypsány všechny nutné importy pro fungování aplikace:
```
import android.graphics.Color
import android.graphics.drawable.ColorDrawable
import android.os.Bundle
import android.view.View
import android.widget.AdapterView
import android.widget.ArrayAdapter
import androidx.activity.enableEdgeToEdge
import androidx.appcompat.app.AppCompatActivity
import androidx.core.view.ViewCompat
import androidx.core.view.WindowInsetsCompat
import com.example.myapp017asemestralniprojekt.databinding.ActivityMainBinding
import androidx.recyclerview.widget.LinearLayoutManager
import android.widget.EditText
import android.widget.Spinner
import android.widget.TextView
import androidx.appcompat.app.AlertDialog
import androidx.lifecycle.lifecycleScope
import androidx.room.Room
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.launch
```
### 4.1.2 Nové proměnné
Zde jsou vypsány všechny globální proměnné. Umístěte je uvnitř třídy `class MainActivity : AppCompatActivity() {` vně funkce `onCreate`. Zde jsou proměnné:
```
    private lateinit var binding: ActivityMainBinding
    private lateinit var noteAdapter: NoteAdapter
    private lateinit var database: NoteHubDatabase
    private var isNameAscending = true // Pro sledování stavu řazení podle názvu
    private var currentCategory: String = "Vše" // Aktuálně vybraná kategorie
```
## 4.2 Funkce
V této kapitole jsou sepsány všechny použité funkce v rámci projektu.
### 4.2.1 `showAddNoteDialog`
Otevře dialogové okno, které umožňuje uživatelům přidat novou poznámku. Uživatel může zadat název, obsah, recept a vybrat kategorii.
Kód funkce:
```
private fun showAddNoteDialog() {
        val dialogView = layoutInflater.inflate(R.layout.dialog_add_note, null)
        val titleEditText = dialogView.findViewById<EditText>(R.id.editTextTitle)
        val contentEditText = dialogView.findViewById<EditText>(R.id.editTextContent)
        val spinnerCategory = dialogView.findViewById<Spinner>(R.id.spinnerCategory)
        val recipeEditText = dialogView.findViewById<EditText>(R.id.editTextRecipe)


        // Načtení kategorií z databáze a jejich zobrazení ve Spinneru
        lifecycleScope.launch {
            val categories = database.categoryDao().getAllCategories().first()  // Načteme kategorie
            val categoryNames = categories.map { it.name }  // Převedeme na seznam názvů kategorií
            val adapter =
                ArrayAdapter(this@MainActivity, android.R.layout.simple_spinner_item, categoryNames)
            adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
            spinnerCategory.adapter = adapter
        }

        val dialog = AlertDialog.Builder(this)
            .setTitle("Přidat poznámku")
            .setView(dialogView)
            .setPositiveButton("Přidat") { _, _ ->
                val title = titleEditText.text.toString()
                val content = contentEditText.text.toString()
                val recipe = recipeEditText.text.toString()
                val selectedCategory =
                    spinnerCategory.selectedItem.toString()  // Získáme vybranou kategorii

                // Najdeme ID vybrané kategorie
                lifecycleScope.launch {
                    val category = database.categoryDao().getCategoryByName(selectedCategory)
                    if (category != null) {
                        addNoteToDatabase(title, content, category.id, recipe)
                    }
                }
            }
            .setNegativeButton("Zrušit", null)
            .create()

        dialog.show()
    }
```
### 4.2.2 `addNoteToDatabase`
Přidává novou poznámku do databáze na základě informací zadaných uživatelem a následně aktualizuje seznam poznámek.
Kód funkce:
```
private fun addNoteToDatabase(title: String, content: String, categoryId: Int, recipe: String) {
        lifecycleScope.launch {
            val newNote = Note(title = title, content = content, categoryId = categoryId, recipe = recipe)
            database.noteDao().insert(newNote)  // Vloží poznámku do databáze
            loadNotes()  // Aktualizuje seznam poznámek
        }
    }
```
### 4.2.3 `loadNotes`
Načítá poznámky z databáze a zobrazuje je v seznamu. Zohledňuje aktuálně vybranou kategorii a způsob řazení.
Kód funkce:
```
private fun loadNotes() {
        lifecycleScope.launch {
            var notes = if (currentCategory == "Vše") {
                database.noteDao().getAllNotes().first()
            } else {
                val category = database.categoryDao().getCategoryByName(currentCategory)
                if (category != null) {
                    database.noteDao().getNotesByCategoryId(category.id).first()
                } else {
                    emptyList()
                }
            }

            // Aplikujeme řazení podle názvu
            if (isNameAscending) {
                notes = notes.sortedWith(compareBy {
                    it.title?.lowercase() ?: ""
                }) // Ignorujeme velká/malá písmena
            } else {
                notes = notes.sortedWith(compareByDescending { it.title?.lowercase() ?: "" })
            }

            // Aktualizace RecyclerView
            noteAdapter = NoteAdapter(
                notes = notes,
                onDeleteClick = { note -> deleteNote(note) },
                onEditClick = { note -> editNote(note) },
                onShowClick = {note-> showNote(note)},
                lifecycleScope = lifecycleScope,
                database = database
            )
            binding.recyclerView.adapter = noteAdapter
        }
    }
```
### 4.2.4 `deleteNote`
Odstraňuje vybranou poznámku z databáze a zajišťuje aktualizaci zobrazeného seznamu.
Kód funkce:
```
private fun deleteNote(note: Note) {
        lifecycleScope.launch {
            database.noteDao().delete(note)  // Smazání poznámky z databáze
            loadNotes()  // Aktualizace seznamu poznámek
        }
    }
```
### 4.2.5 `showNote`
Zobrazuje dialogové okno s detaily vybrané poznámky, včetně ingrediencí, receptu a kategorie.
Kód funkce:
```
private fun showNote(note: Note) {
        val dialogView = layoutInflater.inflate(R.layout.dialog_show_note, null)
        //val titleTextView = dialogView.findViewById<TextView>(R.id.tvTitle)
        val contentTextView = dialogView.findViewById<TextView>(R.id.tvIngredience)
        val recipeTextView = dialogView.findViewById<TextView>(R.id.tvRecept)
        val categoryTextView = dialogView.findViewById<TextView>(R.id.spinnerCategory)
    // Fill the TextViews with note data
        //titleTextView.text = note.title
        val ingredience = note.content.replace(",", "\n")
        contentTextView.text = ingredience

        recipeTextView.text = note.recipe

        lifecycleScope.launch {
            val category = note.categoryId?.let { database.categoryDao().getCategoryById(it) }
            categoryTextView.text = category?.name ?: "Unknown Category"
        }

        val dialog = AlertDialog.Builder(this)
            .setTitle("${note.title}")
            .setView(dialogView)
            .setPositiveButton("OK", null)
            .create()
        dialog.show()
    }
```
### 4.2.6 `insertSampleNotes`
Vkládá do databáze několik ukázkových poznámek pro testovací účely. **Tato funkce není ve finální aplikaci použita**
Kód funkce:
```
private fun insertSampleNotes() {
        lifecycleScope.launch {
            val sampleNotes = listOf(
                Note(title = "Vzorek 1", content = "Obsah první testovací poznámky", recipe = "blabla"),
                Note(title = "Vzorek 2", content = "Obsah druhé testovací poznámky", recipe = "blabla"),
                Note(title = "Vzorek 3", content = "Obsah třetí testovací poznámky", recipe = "blabla")
            )
            sampleNotes.forEach { database.noteDao().insert(it) }
        }
    }
```
### 4.2.7 `editNote`
Otevře dialogové okno pro úpravu existující poznámky. Uživatel může změnit název, obsah, recept nebo kategorii. Aktualizované informace jsou uloženy do databáze.
Kód funkce:
```
private fun editNote(note: Note) {
        val dialogView = layoutInflater.inflate(R.layout.dialog_add_note, null)
        val titleEditText = dialogView.findViewById<EditText>(R.id.editTextTitle)
        val contentEditText = dialogView.findViewById<EditText>(R.id.editTextContent)
        val spinnerCategory = dialogView.findViewById<Spinner>(R.id.spinnerCategory)
        val recipeEditText = dialogView.findViewById<EditText>(R.id.editTextRecipe)


        // Předvyplnění stávajících dat poznámky
        titleEditText.setText(note.title)
        contentEditText.setText(note.content)
        recipeEditText.setText(note.recipe)


        lifecycleScope.launch {
            val categories = database.categoryDao().getAllCategories().first()
            val categoryNames = categories.map { it.name }
            val adapter =
                ArrayAdapter(this@MainActivity, android.R.layout.simple_spinner_item, categoryNames)
            adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
            spinnerCategory.adapter = adapter

            val currentCategory = categories.find { it.id == note.categoryId }
            val currentPosition = categoryNames.indexOf(currentCategory?.name)
            if (currentPosition >= 0) spinnerCategory.setSelection(currentPosition)
        }

        val dialog = AlertDialog.Builder(this)
            .setTitle("Upravit poznámku")
            .setView(dialogView)
            .setPositiveButton("Uložit") { _, _ ->
                val updatedTitle = titleEditText.text.toString()
                val updatedContent = contentEditText.text.toString()
                val selectedCategoryName = spinnerCategory.selectedItem.toString()

                lifecycleScope.launch {
                    val selectedCategory =
                        database.categoryDao().getCategoryByName(selectedCategoryName)
                    if (selectedCategory != null) {
                        val updatedNote = note.copy(
                            title = updatedTitle,
                            content = updatedContent,
                            categoryId = selectedCategory.id
                        )
                        database.noteDao().update(updatedNote)
                        loadNotes()
                    }
                }
            }
            .setNegativeButton("Zrušit", null)
            .create()

        dialog.show()
    }
```
### 4.2.8 `insertDefaultCategories`
Zajišťuje, že v databázi jsou k dispozici výchozí kategorie. Pokud chybí, vloží je do tabulky.
Kód funkce:
```
private fun insertDefaultCategories() {
        lifecycleScope.launch {
            val defaultCategories = listOf(
                "Předkrmy",
                "Polévky",
                "Hlavní chody",
                "Saláty",
                "Dezerty",
                "Pomazánky"
            )

            for (categoryName in defaultCategories) {
                val existingCategory = database.categoryDao().getCategoryByName(categoryName)
                if (existingCategory == null) {
                    // Kategorie s tímto názvem neexistuje, vložíme ji
                    database.categoryDao().insert(Category(name = categoryName))
                }
            }
        }
    }
```
### 4.2.9 `insertDefaultTags`
Kontroluje, zda jsou v databázi výchozí štítky, a pokud chybí, přidá je. **Tato funkce není ve výsledné aplikaci použita.**
Kód funkce:
```
private fun insertDefaultTags() {
        lifecycleScope.launch {
            val existingTags =
                database.tagDao().getAllTags().first()  // Použití first() pro získání seznamu
            if (existingTags.isEmpty()) {
                val defaultTags = listOf(
                    Tag(name = "Důležité"),
                    Tag(name = "Rychlé úkoly"),
                    Tag(name = "Projekt"),
                    Tag(name = "Nápad")
                )
                defaultTags.forEach { database.tagDao().insert(it) }
            }
        }
    }
```
### 4.2.10 `setupUI`
Nastavuje uživatelské rozhraní aplikace, včetně filtrů a tlačítek pro řazení.
Kód funkce:
```
private fun setupUI() {
        setupFilterSpinner()
        setupSortButtons()
    }
```
### 4.2.11 `setupFilterSpinner`
Nastavuje Spinner pro filtrování poznámek podle kategorií. Přidává možnost "Vše" pro zobrazení všech poznámek bez filtru.
Kód funkce:
```
private fun setupFilterSpinner() {
        lifecycleScope.launch {
            val categories = database.categoryDao().getAllCategories().first()
            val categoryNames = categories.map { it.name }.toMutableList()
            categoryNames.add(0, "Vše") // Přidáme možnost "Vše"

            val adapter =
                ArrayAdapter(this@MainActivity, android.R.layout.simple_spinner_item, categoryNames)
            adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
            binding.spinnerFilterCategory.adapter = adapter

            // Nastavení OnItemSelectedListener
            binding.spinnerFilterCategory.onItemSelectedListener =
                object : AdapterView.OnItemSelectedListener {
                    override fun onItemSelected(
                        parent: AdapterView<*>?,
                        view: View?,
                        position: Int,
                        id: Long
                    ) {
                        currentCategory = categoryNames[position]
                        loadNotes() // Načte poznámky podle vybrané kategorie
                    }

                    override fun onNothingSelected(parent: AdapterView<*>?) {
                        // Není třeba nic dělat, když není nic vybráno
                    }
                }
        }
    }
```
### 4.2.12 `setupSortButtons`
Přidává funkčnost pro přepínání řazení poznámek podle názvu vzestupně nebo sestupně.
Kód funkce:
```
private fun setupSortButtons() {
        binding.btnSortByName.setOnClickListener {
            isNameAscending = !isNameAscending
            loadNotes()
        }
    }
```
## 4.3 Hlavní funkce `onCreate`
Tato metoda inicializuje hlavní aktivitu aplikace, nastaví uživatelské rozhraní a připraví databázi. Zahrnuje také zavedení výchozích kategorií, zpracování tlačítek a zobrazení seznamu poznámek.
Kód funkce:
```
override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Inicializace databáze
        database = NoteHubDatabaseInstance.getDatabase(this)

        insertDefaultCategories()
        //insertDefaultTags()

//        val db = Room.databaseBuilder(
//            this,
//            NoteHubDatabase::class.java,
//            "notehub_database"
//        ).build()


        val actionBar = supportActionBar
        if (actionBar != null) {
            actionBar.setBackgroundDrawable(ColorDrawable(Color.parseColor("#6200EE")))
        }

        //supportActionBar?.title = "Your Preferred Title"


        // Nastavení uživatelského rozhraní (filtry, řazení atd.)
        setupUI()

        binding.recyclerView.layoutManager = LinearLayoutManager(this)
        //noteAdapter = NoteAdapter(getSampleNotes())

        //*****************
        //noteAdapter = NoteAdapter(emptyList()) // Inicializace s prázdným seznamem
        //binding.recyclerView.adapter = noteAdapter


        // Vložení testovacích dat
        //insertSampleNotes()
        // Načtení poznámek z databáze
        loadNotes()

        binding.fabAddNote.setOnClickListener {
            showAddNoteDialog()

        }
    }
```
## 4.4 Revize celého souboru `MainActivity.kt`
```
package com.example.myapp017asemestralniprojekt

import android.graphics.Color
import android.graphics.drawable.ColorDrawable
import android.os.Bundle
import android.view.View
import android.widget.AdapterView
import android.widget.ArrayAdapter
import androidx.activity.enableEdgeToEdge
import androidx.appcompat.app.AppCompatActivity
import androidx.core.view.ViewCompat
import androidx.core.view.WindowInsetsCompat
import com.example.myapp017asemestralniprojekt.databinding.ActivityMainBinding
import androidx.recyclerview.widget.LinearLayoutManager
import android.widget.EditText
import android.widget.Spinner
import android.widget.TextView
import androidx.appcompat.app.AlertDialog
import androidx.lifecycle.lifecycleScope
import androidx.room.Room
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.launch

class MainActivity : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding
    private lateinit var noteAdapter: NoteAdapter
    private lateinit var database: NoteHubDatabase
    private var isNameAscending = true // Pro sledování stavu řazení podle názvu
    private var currentCategory: String = "Vše" // Aktuálně vybraná kategorie

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Inicializace databáze
        database = NoteHubDatabaseInstance.getDatabase(this)

        insertDefaultCategories()
        //insertDefaultTags()

//        val db = Room.databaseBuilder(
//            this,
//            NoteHubDatabase::class.java,
//            "notehub_database"
//        ).build()


        val actionBar = supportActionBar
        if (actionBar != null) {
            actionBar.setBackgroundDrawable(ColorDrawable(Color.parseColor("#6200EE")))
        }

        //supportActionBar?.title = "Your Preferred Title"


        // Nastavení uživatelského rozhraní (filtry, řazení atd.)
        setupUI()

        binding.recyclerView.layoutManager = LinearLayoutManager(this)
        //noteAdapter = NoteAdapter(getSampleNotes())

        //*****************
        //noteAdapter = NoteAdapter(emptyList()) // Inicializace s prázdným seznamem
        //binding.recyclerView.adapter = noteAdapter


        // Vložení testovacích dat
        //insertSampleNotes()
        // Načtení poznámek z databáze
        loadNotes()

        binding.fabAddNote.setOnClickListener {
            showAddNoteDialog()

        }
    }

    private fun showAddNoteDialog() {
        val dialogView = layoutInflater.inflate(R.layout.dialog_add_note, null)
        val titleEditText = dialogView.findViewById<EditText>(R.id.editTextTitle)
        val contentEditText = dialogView.findViewById<EditText>(R.id.editTextContent)
        val spinnerCategory = dialogView.findViewById<Spinner>(R.id.spinnerCategory)
        val recipeEditText = dialogView.findViewById<EditText>(R.id.editTextRecipe)


        // Načtení kategorií z databáze a jejich zobrazení ve Spinneru
        lifecycleScope.launch {
            val categories = database.categoryDao().getAllCategories().first()  // Načteme kategorie
            val categoryNames = categories.map { it.name }  // Převedeme na seznam názvů kategorií
            val adapter =
                ArrayAdapter(this@MainActivity, android.R.layout.simple_spinner_item, categoryNames)
            adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
            spinnerCategory.adapter = adapter
        }

        val dialog = AlertDialog.Builder(this)
            .setTitle("Přidat poznámku")
            .setView(dialogView)
            .setPositiveButton("Přidat") { _, _ ->
                val title = titleEditText.text.toString()
                val content = contentEditText.text.toString()
                val recipe = recipeEditText.text.toString()
                val selectedCategory =
                    spinnerCategory.selectedItem.toString()  // Získáme vybranou kategorii

                // Najdeme ID vybrané kategorie
                lifecycleScope.launch {
                    val category = database.categoryDao().getCategoryByName(selectedCategory)
                    if (category != null) {
                        addNoteToDatabase(title, content, category.id, recipe)
                    }
                }
            }
            .setNegativeButton("Zrušit", null)
            .create()

        dialog.show()
    }

    private fun addNoteToDatabase(title: String, content: String, categoryId: Int, recipe: String) {
        lifecycleScope.launch {
            val newNote = Note(title = title, content = content, categoryId = categoryId, recipe = recipe)
            database.noteDao().insert(newNote)  // Vloží poznámku do databáze
            loadNotes()  // Aktualizuje seznam poznámek
        }
    }

    private fun loadNotes() {
        lifecycleScope.launch {
            var notes = if (currentCategory == "Vše") {
                database.noteDao().getAllNotes().first()
            } else {
                val category = database.categoryDao().getCategoryByName(currentCategory)
                if (category != null) {
                    database.noteDao().getNotesByCategoryId(category.id).first()
                } else {
                    emptyList()
                }
            }

            // Aplikujeme řazení podle názvu
            if (isNameAscending) {
                notes = notes.sortedWith(compareBy {
                    it.title?.lowercase() ?: ""
                }) // Ignorujeme velká/malá písmena
            } else {
                notes = notes.sortedWith(compareByDescending { it.title?.lowercase() ?: "" })
            }

            // Aktualizace RecyclerView
            noteAdapter = NoteAdapter(
                notes = notes,
                onDeleteClick = { note -> deleteNote(note) },
                onEditClick = { note -> editNote(note) },
                onShowClick = {note-> showNote(note)},
                lifecycleScope = lifecycleScope,
                database = database
            )
            binding.recyclerView.adapter = noteAdapter
        }
    }

    private fun deleteNote(note: Note) {
        lifecycleScope.launch {
            database.noteDao().delete(note)  // Smazání poznámky z databáze
            loadNotes()  // Aktualizace seznamu poznámek
        }
    }

//    private fun showNote (note: Note) {
//
//        lifecycleScope.launch {
//            loadNotes()  // Aktualizace seznamu poznámek
//        }
//    }

    private fun showNote(note: Note) {
        val dialogView = layoutInflater.inflate(R.layout.dialog_show_note, null)
        //val titleTextView = dialogView.findViewById<TextView>(R.id.tvTitle)
        val contentTextView = dialogView.findViewById<TextView>(R.id.tvIngredience)
        val recipeTextView = dialogView.findViewById<TextView>(R.id.tvRecept)
        val categoryTextView = dialogView.findViewById<TextView>(R.id.spinnerCategory)
    // Fill the TextViews with note data
        //titleTextView.text = note.title
        val ingredience = note.content.replace(",", "\n")
        contentTextView.text = ingredience

        recipeTextView.text = note.recipe

        lifecycleScope.launch {
            val category = note.categoryId?.let { database.categoryDao().getCategoryById(it) }
            categoryTextView.text = category?.name ?: "Unknown Category"
        }

        val dialog = AlertDialog.Builder(this)
            .setTitle("${note.title}")
            .setView(dialogView)
            .setPositiveButton("OK", null)
            .create()
        dialog.show()
    }

    private fun insertSampleNotes() {
        lifecycleScope.launch {
            val sampleNotes = listOf(
                Note(title = "Vzorek 1", content = "Obsah první testovací poznámky", recipe = "blabla"),
                Note(title = "Vzorek 2", content = "Obsah druhé testovací poznámky", recipe = "blabla"),
                Note(title = "Vzorek 3", content = "Obsah třetí testovací poznámky", recipe = "blabla")
            )
            sampleNotes.forEach { database.noteDao().insert(it) }
        }
    }

    private fun editNote(note: Note) {
        val dialogView = layoutInflater.inflate(R.layout.dialog_add_note, null)
        val titleEditText = dialogView.findViewById<EditText>(R.id.editTextTitle)
        val contentEditText = dialogView.findViewById<EditText>(R.id.editTextContent)
        val spinnerCategory = dialogView.findViewById<Spinner>(R.id.spinnerCategory)
        val recipeEditText = dialogView.findViewById<EditText>(R.id.editTextRecipe)


        // Předvyplnění stávajících dat poznámky
        titleEditText.setText(note.title)
        contentEditText.setText(note.content)
        recipeEditText.setText(note.recipe)


        lifecycleScope.launch {
            val categories = database.categoryDao().getAllCategories().first()
            val categoryNames = categories.map { it.name }
            val adapter =
                ArrayAdapter(this@MainActivity, android.R.layout.simple_spinner_item, categoryNames)
            adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
            spinnerCategory.adapter = adapter

            val currentCategory = categories.find { it.id == note.categoryId }
            val currentPosition = categoryNames.indexOf(currentCategory?.name)
            if (currentPosition >= 0) spinnerCategory.setSelection(currentPosition)
        }

        val dialog = AlertDialog.Builder(this)
            .setTitle("Upravit poznámku")
            .setView(dialogView)
            .setPositiveButton("Uložit") { _, _ ->
                val updatedTitle = titleEditText.text.toString()
                val updatedContent = contentEditText.text.toString()
                val selectedCategoryName = spinnerCategory.selectedItem.toString()

                lifecycleScope.launch {
                    val selectedCategory =
                        database.categoryDao().getCategoryByName(selectedCategoryName)
                    if (selectedCategory != null) {
                        val updatedNote = note.copy(
                            title = updatedTitle,
                            content = updatedContent,
                            categoryId = selectedCategory.id
                        )
                        database.noteDao().update(updatedNote)
                        loadNotes()
                    }
                }
            }
            .setNegativeButton("Zrušit", null)
            .create()

        dialog.show()
    }

    private fun insertDefaultCategories() {
        lifecycleScope.launch {
            val defaultCategories = listOf(
                "Předkrmy",
                "Polévky",
                "Hlavní chody",
                "Saláty",
                "Dezerty",
                "Pomazánky"
            )

            for (categoryName in defaultCategories) {
                val existingCategory = database.categoryDao().getCategoryByName(categoryName)
                if (existingCategory == null) {
                    // Kategorie s tímto názvem neexistuje, vložíme ji
                    database.categoryDao().insert(Category(name = categoryName))
                }
            }
        }
    }

    private fun insertDefaultTags() {
        lifecycleScope.launch {
            val existingTags =
                database.tagDao().getAllTags().first()  // Použití first() pro získání seznamu
            if (existingTags.isEmpty()) {
                val defaultTags = listOf(
                    Tag(name = "Důležité"),
                    Tag(name = "Rychlé úkoly"),
                    Tag(name = "Projekt"),
                    Tag(name = "Nápad")
                )
                defaultTags.forEach { database.tagDao().insert(it) }
            }
        }
    }

    private fun setupUI() {
        setupFilterSpinner()
        setupSortButtons()
    }

    private fun setupFilterSpinner() {
        lifecycleScope.launch {
            val categories = database.categoryDao().getAllCategories().first()
            val categoryNames = categories.map { it.name }.toMutableList()
            categoryNames.add(0, "Vše") // Přidáme možnost "Vše"

            val adapter =
                ArrayAdapter(this@MainActivity, android.R.layout.simple_spinner_item, categoryNames)
            adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
            binding.spinnerFilterCategory.adapter = adapter

            // Nastavení OnItemSelectedListener
            binding.spinnerFilterCategory.onItemSelectedListener =
                object : AdapterView.OnItemSelectedListener {
                    override fun onItemSelected(
                        parent: AdapterView<*>?,
                        view: View?,
                        position: Int,
                        id: Long
                    ) {
                        currentCategory = categoryNames[position]
                        loadNotes() // Načte poznámky podle vybrané kategorie
                    }

                    override fun onNothingSelected(parent: AdapterView<*>?) {
                        // Není třeba nic dělat, když není nic vybráno
                    }
                }
        }
    }

    private fun setupSortButtons() {
        binding.btnSortByName.setOnClickListener {
            isNameAscending = !isNameAscending
            loadNotes()
        }
    }
}

```




