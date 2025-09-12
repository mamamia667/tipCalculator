# TipCalculator — Jetpack Compose (Material 3)

Application Android simple pour calculer le pourboire à partir du montant de l’addition et d’un pourcentage saisi, avec option d’arrondi.

## ✨ Fonctionnalités
- Saisie du montant
- Saisie du pourcentage
- Interrupteur pour arrondir le pourboire
- Affichage du pourboire formaté en devise locale
- UI Jetpack Compose + Material 3
- Preview Compose incluse

## ✅ Prérequis
- Android Studio récent
- Kotlin activé
- compileSdk : 35
- minSdk : 24

## ⚙️ Configuration Gradle
```kotlin
android {
    namespace = "com.example.tipcalculator"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.example.tipcalculator"
        minSdk = 24
        targetSdk = 35
        versionCode = 1
        versionName = "1.0"
    }

    buildFeatures { compose = true }
    composeOptions {
        kotlinCompilerExtensionVersion = "<latest>"
    }
}

dependencies {
    implementation(platform("androidx.compose:compose-bom:<latest>"))
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.activity:activity-compose:1.9.0")
    debugImplementation("androidx.compose.ui:ui-tooling")
}
```

## 🖼️ Ressources

### `res/values/strings.xml`
```xml
<resources>
    <string name="app_name">TipCalculator</string>
    <string name="calculate_tip">Calculer le pourboire</string>
    <string name="bill_amount">Montant de l’addition</string>
    <string name="how_was_the_service">Pourcentage du service (%)</string>
    <string name="round_up_tip">Arrondir le pourboire</string>
    <string name="tip_amount">Pourboire : %1$s</string>
</resources>
```

### Icônes (`res/drawable/`)
- money.xml → icône Material `attach_money`
- percent.xml → icône Material `percent`

## 🧱 Organisation du code
- MainActivity : point d’entrée
- TipTimeLayout() : UI principale
- EditNumberField : champ numérique avec icône
- RoundTheTipRow : ligne avec libellé et interrupteur
- calculateTip : calcule et formate le pourboire

## ▶️ Lancer l’application
1. Ouvrir dans Android Studio
2. Synchroniser Gradle
3. Lancer sur émulateur ou appareil

## 🔧 Personnalisation
- Pourcentage par défaut : `mutableStateOf("15")`
- Ajuster les `Modifier` pour la mise en page
- Modifier la devise avec `NumberFormat.getCurrencyInstance()`

## 📜 Licence
Ajoutez la licence de votre choix
