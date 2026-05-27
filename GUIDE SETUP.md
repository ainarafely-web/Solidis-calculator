# 🚀 Guide Complet - Configuration GitHub & GitHub Pages

## Étape 1: Créer un compte GitHub (Si vous n’en avez pas)

1. Allez sur **[github.com](https://github.com)**
1. Cliquez sur **« Sign up »** (en haut à droite)
1. Entrez votre adresse email
1. Créez un mot de passe sécurisé
1. Choisissez un nom d’utilisateur (ex: `aina-solidis`)
1. Confirmez votre email

-----

## Étape 2: Créer le Dépôt

### Méthode A: Interface Web (Plus facile)

1. Connectez-vous à **[github.com](https://github.com)**
1. Cliquez sur le **`+`** (en haut à droite) → **« New repository »**
1. Remplissez les informations:
- **Repository name**: `solidis-calculator`
- **Description**: “Calculateur financier SOLIDIS pour échéanciers et estimations salariales”
- **Public** ✅ (important pour GitHub Pages)
- **Add a README file** ✅
- **.gitignore** → Select: None (on l’a fourni)
1. Cliquez sur **« Create repository »**

-----

## Étape 3: Uploader les Fichiers

### Méthode A: Web (Drag & Drop - Plus simple)

1. Allez dans votre dépôt GitHub
1. Cliquez sur **« Add file »** → **« Upload files »**
1. **Drag & drop** les fichiers:
- `index.html`
- `loan-calculator.html`
- `README.md`
- `.gitignore`
1. Cliquez sur **« Commit changes »**

### Méthode B: Terminal (Pour développeurs)

```bash
# Clonez le dépôt
git clone https://github.com/VOTRE-USERNAME/solidis-calculator.git
cd solidis-calculator

# Copiez les fichiers dans le dossier
cp index.html loan-calculator.html README.md .gitignore ./

# Committez et poussez
git add .
git commit -m "Initial commit: SOLIDIS calculator"
git push origin main
```

-----

## Étape 4: Activer GitHub Pages

1. Allez dans votre dépôt → **⚙️ Settings** (en haut)
1. Cliquez sur **« Pages »** (à gauche, sous “Code and automation”)
1. Sous **“Source”**, sélectionnez:
- **Branch**: `main`
- **Folder**: `/ (root)`
1. Cliquez sur **« Save »**

**Attendez 1-2 minutes** que GitHub crée votre site…

-----

## Étape 5: Accéder à Votre Application

✅ **Votre URL**: `https://votre-username.github.io/solidis-calculator`

Exemple:

- Dépôt: `https://github.com/aina-solidis/solidis-calculator`
- **Application**: `https://aina-solidis.github.io/solidis-calculator` ✅

-----

## 📱 Sur iPhone

### Créer un Raccourci sur l’Écran d’Accueil

1. Ouvrez **Safari** sur votre iPhone
1. Allez à `https://votre-username.github.io/solidis-calculator`
1. Appuyez sur l’**icône Partage** (carré avec flèche ↗️)
1. Sélectionnez **« Ajouter à l’écran d’accueil »**
1. **Renommez** : “SOLIDIS Prêts” (ou ce que vous préférez)
1. Appuyez sur **« Ajouter »** (en haut à droite)

L’app apparaît maintenant sur votre écran d’accueil ! 🎉

### Utilisation Hors Ligne

Une fois ajoutée à l’écran d’accueil, l’app fonctionne **sans internet** (technologie PWA).

-----

## 🔄 Mettre à Jour l’Application

### Via Web (Plus facile)

1. Allez dans votre dépôt GitHub
1. Cliquez sur le fichier à modifier (ex: `loan-calculator.html`)
1. Cliquez sur l’**icône crayon** (Edit) en haut à droite
1. Modifiez le contenu
1. Cliquez sur **« Commit changes »** en bas

**C’est automatiquement mis à jour** (attendez 1-2 minutes) ✅

### Via Terminal

```bash
cd solidis-calculator
# Faites vos modifications...
git add .
git commit -m "Update: [description de vos changements]"
git push origin main
```

-----

## 🎨 Personnalisation (Optionnel)

### Changer le Nom du Dépôt

Settings → Repository name → Entrez le nouveau nom

### Ajouter une Icône

1. Créez une image 192x192 pixels (PNG)
1. Nommez-la `icon.png`
1. Uploadez-la dans le dépôt
1. Dans `index.html`, changez:

```html
<link rel="icon" href="icon.png">
```

### Ajouter une Image d’Accueil

Dans `README.md`, ajoutez:

```markdown
![SOLIDIS](https://via.placeholder.com/800x400)
```

-----

## 🆘 Dépannage

### L’app n’apparaît pas ?

- ✅ Attendez 2-3 minutes (propagation GitHub Pages)
- ✅ Videz le cache: Ctrl+Shift+R (Windows/Linux) ou Cmd+Shift+R (Mac)
- ✅ Vérifiez que le dépôt est **PUBLIC**

### L’URL est différente ?

- GitHub Pages crée toujours: `https://[username].github.io/[repo-name]`
- Si votre dépôt s’appelle `calculator`, c’est: `.../calculator`
- Si vous créez `[username].github.io`, l’URL est directe: `.../`

### Les fichiers ne s’affichent pas ?

- Vérifiez que `Settings` → `Pages` → `Source` = `main / (root)`
- Attendez quelques minutes

-----

## 📋 Checklist Finale

- [ ] Compte GitHub créé
- [ ] Dépôt `solidis-calculator` créé (PUBLIC)
- [ ] Fichiers uploadés:
  - [ ] `index.html`
  - [ ] `loan-calculator.html`
  - [ ] `README.md`
  - [ ] `.gitignore`
- [ ] GitHub Pages activé (Settings → Pages)
- [ ] Site accessible à `https://username.github.io/solidis-calculator`
- [ ] Test sur iPhone/Safari ✅
- [ ] Raccourci créé sur écran d’accueil

-----

## 💡 Conseils Pro

1. **Partagez le lien facilement**
   
   ```
   https://your-username.github.io/solidis-calculator
   ```
1. **Créez un QR Code** (gratuit sur qr-code-generator.com)
- Pointe vers votre URL
- À partager avec l’équipe
1. **Sauvegardez vos modifications**
- GitHub garde l’historique complet
- Cliquez sur l’onglet “Commits” pour voir l’historique
1. **Collaborez**
- Invitez des collègues à être contributeurs
- Settings → Collaborators → Add people

-----

## 🎉 C’est Prêt !

Votre calculateur SOLIDIS est maintenant **public**, **gratuit**, **sécurisé** et **toujours accessible** !

**Questions ?** Consultez la [documentation officielle GitHub Pages](https://docs.github.com/en/pages)

-----

**Version**: 1.0  
**Dernière mise à jour**: 27 Mai 2026  
**Support**: SOLIDIS - Madagascar