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
## 2.2 Příprava vlastního action baru `custom_action_bar.xml`
## 2.3 Použité barvy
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


# 3 Logika aplikace
