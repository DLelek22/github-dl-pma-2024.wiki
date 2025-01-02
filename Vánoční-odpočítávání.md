# 1 Založení a příprava projektu

Tato kapitola popisuje, jak připravit projekt s využitím **Linear Layout** v Android Studiu a nastavit binding pro snadnější práci s layouty.

---

## 1.1 Vytvoření projektu

Začněte vytvořením nového projektu v Android Studiu se šablonou **Empty Views Activity**.

---

## 1.2 Úprava souboru `build.gradle.kts`

### 1.2.1 Nastavení `compileSdk`

Pro správné fungování aplikace změňte hodnotu `compileSdk` na nejnovější dostupnou verzi. Aktuálně je to verze **35**. Otevřete soubor `build.gradle.kts` a upravte část:

```kotlin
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
## 2.2 Příprava vlastního action baru `custom_action_bar.xml`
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
Pro přidání ikony vytvořte v drawable nový xml soubor a vložte následující kód:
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
