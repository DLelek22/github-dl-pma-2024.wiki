# Možnosti ukládání dat v Android aplikacích
Tato stránka popisuje základní možnosti ukládání dat v Android aplikacích. Níže najdete přehled nejběžnějších způsobů ukládání a příklady jejich využití.

## 1. Shared Preferences
Shared Preferences je jednoduchý způsob, jak ukládat malá množství dat ve formě klíč-hodnota, obvykle pro uložení nastavení aplikace nebo preferencí uživatele. Data jsou uložena ve formátu XML a jsou přístupná pouze v rámci aplikace, pokud nejsou sdílena s jinými aplikacemi.

### Základní informace
Vhodné pro ukládání jednoduchých dat (jako boolean, int, float, String).
Data jsou trvale uložena, dokud nejsou explicitně smazána.
Nezávisí na připojení k internetu a data jsou rychle přístupná.
Základní kód:
```
// Inicializace DataStore
val dataStore: DataStore<Preferences> = context.createDataStore(name = "moje_datastore")

// Uložení hodnoty
suspend fun ulozHodnotu(hodnota: String) {
    dataStore.edit { preferences ->
        preferences[stringPreferencesKey("klíč")] = hodnota
    }
}

// Načtení hodnoty
val hodnotaFlow: Flow<String?> = dataStore.data
    .map { preferences ->
        preferences[stringPreferencesKey("klíč")]
    }
```


2. DataStore
DataStore je modernější náhrada za Shared Preferences, která nabízí bezpečnější a spolehlivější způsob ukládání klíč-hodnota dat. DataStore využívá Kotlin Coroutines a Flow, což umožňuje asynchronní a reaktivní přístup k datům.

Základní informace
Vhodné pro ukládání strukturovanějších dat, větších než Shared Preferences.
Podporuje asynchronní zápis a čtení, což přispívá k lepší odezvě aplikace.
Dvě varianty: Preferences DataStore (pro klíč-hodnota páry) a Proto DataStore (pro strukturovaná data).
Základní kód pro Preferences DataStore
kotlin
Zkopírovat kód
// Inicializace DataStore
val dataStore: DataStore<Preferences> = context.createDataStore(name = "moje_datastore")

// Uložení hodnoty
suspend fun ulozHodnotu(hodnota: String) {
    dataStore.edit { preferences ->
        preferences[stringPreferencesKey("klíč")] = hodnota
    }
}

// Načtení hodnoty
val hodnotaFlow: Flow<String?> = dataStore.data
    .map { preferences ->
        preferences[stringPreferencesKey("klíč")]
    }
Další možnosti ukládání dat
1. SQLite Database

Vhodné pro ukládání strukturovaných dat.
Používá SQL jazyk, umožňuje složitější dotazy a relace mezi tabulkami.
2. Room Database

Abstrakce nad SQLite pro lepší správu databází v Kotlinu a Java.
Poskytuje asynchronní přístup k datům, podporu transakcí a automatizaci běžných operací.
