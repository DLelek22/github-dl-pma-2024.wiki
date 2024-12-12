# Založení a příprava projektu
Aplikace bude využívat Linear Layout. Byl proto založen projekt Empty Views Activity.

## Úprava souboru _build.gradle.kts_ a příprava pro binding
V _build.gradle.kts_ je nutné změnit `compileSdk` na nejnovější verzi, pro správné fungování aplikace:
```
compileSdk = 35
```
### Příprava projektu pro Binding
V _build.gradle.kts_ pod `android {...}` se přidá následující kód:
```
buildFeatures {
        viewBinding = true
    }
```
V _MainActivity.kt_ přidáme následující příkazy:
```
import com.example.myapp016avanocniappka.databinding.ActivityMainBinding
```
