# Založení a připravení projektu
Aplikace bude využívat `Linear Layout`. Byl proto založen projekt `Empty Views Activity``.

## Úprava souboru _build.gradle.kts_
Nutno změnit `compileSdk` na nejnovější verzi:
```
compileSdk = 35
```
Dále je potřeba připravit projekt na binding, pod `android {...}` se přidá následující kód:
```
buildFeatures {
        viewBinding = true
    }
```