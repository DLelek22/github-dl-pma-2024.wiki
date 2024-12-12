# Založení a příprava projektu

Tato stránka popisuje, jak připravit projekt s využitím **Linear Layout** v Android Studiu a nastavit binding pro snadnější práci s layouty.

---

## 1. Vytvoření projektu

Začněte vytvořením nového projektu v Android Studiu s šablonou **Empty Views Activity**.

---

## 2. Úprava souboru `build.gradle.kts`

### 2.1 Nastavení `compileSdk`

Pro správné fungování aplikace změňte hodnotu `compileSdk` na nejnovější dostupnou verzi. Aktuálně je to verze **35**. Otevřete soubor `build.gradle.kts` a upravte část:

```kotlin
compileSdk = 35

### 
