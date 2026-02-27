# 🚀 Guide — Obtenir l'APK via GitHub Actions

## Ce dont vous avez besoin
- Un compte **GitHub** gratuit → https://github.com
- Le fichier **MoneyReader.zip** (déjà téléchargé)
- **Aucun** Android Studio, aucun JDK à installer !

---

## Étape 1 — Créer un dépôt GitHub

1. Connectez-vous sur https://github.com
2. Cliquez sur **"New repository"** (bouton vert "+")
3. Nom du dépôt : `MoneyReader`
4. Visibilité : **Private** (recommandé, vos données financières)
5. Cliquez **"Create repository"**

---

## Étape 2 — Uploader les fichiers du projet

### Option A — Via l'interface web (plus simple)

1. Dans votre nouveau dépôt, cliquez **"uploading an existing file"**
2. Décompressez `MoneyReader.zip` sur votre PC
3. **Glissez-déposez** TOUT le contenu du dossier `MoneyReader/` dans la page GitHub
4. En bas, cliquez **"Commit changes"**

### Option B — Via Git en ligne de commande

```bash
# Décompressez le ZIP
unzip MoneyReader.zip
cd MoneyReader

# Initialisez Git et poussez
git init
git add .
git commit -m "Initial commit - Money Reader Android app"
git branch -M main
git remote add origin https://github.com/VOTRE_USERNAME/MoneyReader.git
git push -u origin main
```

---

## Étape 3 — Lancer la compilation

La compilation se lance **automatiquement** dès que vous poussez du code.

Sinon, lancez-la manuellement :

1. Dans votre dépôt GitHub, cliquez l'onglet **"Actions"**
2. Dans la liste à gauche, cliquez **"Build APK Money Reader"**
3. Cliquez le bouton **"Run workflow"** → **"Run workflow"** (vert)
4. ⏳ Attendez ~3-5 minutes

---

## Étape 4 — Télécharger l'APK

1. Une fois le workflow terminé (✅ vert), cliquez dessus
2. Descendez jusqu'à la section **"Artifacts"**
3. Cliquez **"MoneyReader-debug-apk"** pour télécharger le ZIP
4. Décompressez → vous obtenez `app-debug.apk`

---

## Étape 5 — Installer l'APK sur Android

### Sur votre téléphone Android :

1. **Transférez** `app-debug.apk` sur votre téléphone (USB, email, Drive...)
2. Allez dans **Paramètres → Sécurité → Sources inconnues** → Activez
   *(ou sur Android 8+ : Paramètres → Applications → autoriser les sources inconnues)*
3. Ouvrez le fichier `.apk` depuis votre gestionnaire de fichiers
4. Appuyez **"Installer"**

---

## ✅ C'est tout !

L'application **Money Reader** est installée. Lancez-la et appuyez sur
**⋮ (menu) → Ouvrir un fichier .mny** pour charger votre fichier Microsoft Money.

---

## ❓ Problèmes fréquents

| Problème | Solution |
|----------|----------|
| Build échoue avec erreur Gradle | Vérifiez que tous les fichiers sont bien uploadés |
| "App not installed" sur Android | Désinstallez une version précédente si existante |
| Fichier .mny ne s'ouvre pas | Assurez-vous que le fichier n'est pas corrompu |
| Soldes incorrects | Certaines versions de Money utilisent un schéma légèrement différent |
