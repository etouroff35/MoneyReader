# 💰 Money Reader — Application Android pour fichiers Microsoft Money (.mny)

## Description

**Money Reader** est une application Android native permettant d'ouvrir, lire et visualiser les fichiers Microsoft Money (`.mny`) directement sur votre téléphone ou tablette Android.

## Fonctionnalités

- 📂 **Ouvrir des fichiers .mny** via le sélecteur de fichiers Android (Storage Access Framework)
- 🏦 **Liste de tous les comptes** (courant, épargne, crédit, investissement, prêt...)
- 💳 **Transactions paginées** par compte ou toutes confondues
- 📊 **Tableau de bord** avec patrimoine net, actifs, dettes et graphique camembert
- 📈 **Analyse des dépenses** par catégorie (top 10, graphique barres)
- 🔐 **Déchiffrement** des fichiers .mny via Jackcess + Jackcess-Encrypt

## Architecture technique

```
fichier.mny  (base Jet chiffrée)
    │
    ▼
Jackcess 4.x + Jackcess-Encrypt 4.x  (Java / Android)
    │  déchiffre et lit les tables :
    │  ACCT · TRN · PAY · CAT · SEC · CRNC
    │
    ▼
MnyParser.kt  (coroutines Kotlin)
    │
    ▼
MainViewModel (LiveData / UiState)
    │
    ▼
Fragments : Dashboard · Accounts · Transactions · Categories
```

## Structure des fichiers .mny (rétro-ingénierie)

Les fichiers .mny sont des bases de données **Microsoft Jet** (identique au format .mdb Access), chiffrées avec un algorithme propriétaire Microsoft.

### Tables principales identifiées

| Table | Description | Colonnes clés |
|-------|-------------|---------------|
| `ACCT` | Comptes | `hacct`, `szFull`, `at`, `amtOpen`, `fClosed` |
| `TRN` | Transactions | `htrn`, `hacct`, `dt`, `amt`, `hpay`, `hcat`, `nrs` |
| `PAY` | Bénéficiaires | `hpay`, `szFull` |
| `CAT` | Catégories | `hcat`, `szFull`, `hcatParent`, `fIncome` |
| `SEC` | Titres financiers | `hsec`, `szFull`, `szSymbol` |
| `CRNC` | Devises | `hcrnc`, `szIsoCode` |
| `SOQ` | Cours des titres | `hsec`, `dt`, `dPrice` |

### Codes de type de compte (`at`)
- `0` = Compte courant
- `1` = Épargne
- `2` = Carte de crédit
- `3` = Investissement
- `5` = Prêt
- `6` = Actif (immobilier...)
- `7` = Espèces

### Codes de statut de transaction (`nrs`)
- `0` = Non rapproché
- `1` = Compensé
- `2` = Rapproché
- `3` = Annulé
- `4` = Électronique

## Dépendances

```gradle
// Lecture fichiers MS Access / .mny
implementation 'com.healthmarketscience.jackcess:jackcess:4.0.5'

// Déchiffrement Money
implementation 'com.healthmarketscience.jackcess:jackcess-encrypt:4.0.2'

// Crypto (requis par jackcess-encrypt)
implementation 'org.bouncycastle:bcprov-jdk15on:1.70'

// Graphiques
implementation 'com.github.PhilJay:MPAndroidChart:v3.1.0'
```

## Installation et compilation

### Prérequis
- Android Studio Hedgehog (2023.1.1) ou supérieur
- JDK 17
- Android SDK 34
- Gradle 8.x

### Compilation
```bash
git clone <ce repo>
cd MoneyReader
./gradlew assembleDebug
# → app/build/outputs/apk/debug/app-debug.apk
```

### Installation sur appareil
```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

## Utilisation

1. Lancez **Money Reader**
2. Appuyez sur **⋮ → Ouvrir un fichier .mny**
3. Naviguez vers votre fichier `.mny` (transfert depuis PC recommandé)
4. L'application parse et affiche tous vos comptes et transactions

## Limitations connues

- 📖 **Lecture seule** — modification des données non supportée
- 🔒 Les **numéros de compte bancaire** restent chiffrés (chiffrement secondaire non cassé)
- 💼 Support limité des éditions **Home & Business** de Money
- 🏦 Testé principalement avec **Money 2005–2008 Deluxe Sunset (US/FR)**

## Ressources

- [Sunriise — outil Java open source pour .mny](https://github.com/hung-le/sunriise2-misc)
- [Jackcess — bibliothèque Java MS Access](https://jackcess.sourceforge.io/)
- [Money Reverse Engineering (LittleGreenGecko)](http://littlegreengecko.com/MSMstuff/money_reverse_engineering.html)
- [Jackcess Encrypt](https://jackcessencrypt.sourceforge.io/)

## Licence

MIT License — Projet open source, non affilié à Microsoft.
