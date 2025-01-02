# Založení a příprava projektu

Tato kapitola popisuje, jak připravit projekt s využitím **Linear Layout** v Android Studiu a nastavit binding pro snadnější práci s layouty.

---

## 1. Vytvoření projektu

Začněte vytvořením nového projektu v Android Studiu se šablonou **Empty Views Activity**.

---

## 2. Úprava souboru `build.gradle.kts`

### 2.1 Nastavení `compileSdk`

Pro správné fungování aplikace změňte hodnotu `compileSdk` na nejnovější dostupnou verzi. Aktuálně je to verze **35**. Otevřete soubor `build.gradle.kts` a upravte část:

```kotlin
compileSdk = 35
```

### 2.2 Příprava pro `binding`
Přidejte následující kód do sekce `android { ... }` v souboru `build.gradle.kts`:
```
buildFeatures {
    viewBinding = true
}
```
Tím povolíte funkci View Binding, která usnadní práci s uživatelským rozhraním.

---

## 3. Nastavení bindingu v `MainActivity.kt`
Do souboru `MainActivity.kt` přidejte následující import:
```
import com.example.myapp016avanocniappka.databinding.ActivityMainBinding
```
Tento import umožní přístup k automaticky generované třídě `ActivityMainBinding`, která odpovídá layoutu `activity_main.xml`.

# Připravení layoutu a vzhledu apliakce

# Logika aplikace
