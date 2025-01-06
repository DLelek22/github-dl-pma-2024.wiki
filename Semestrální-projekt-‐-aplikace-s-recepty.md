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
### Úprava souboru `build.gradle.kts` na úrovni apliakce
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



# Návrh uživatelského rozhraní a vizuálních prvků

# Vytvoření databáze

# Logika aplikace


