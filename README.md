# 💰 SOLIDIS - Calculateur Financier

Calculatrice web pour le calcul d’échéanciers de prêts, d’intérêts capitalisés et d’estimations salariales.

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Version](https://img.shields.io/badge/version-1.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## 🎯 Fonctionnalités

**Crédit**
- **Échéancier** : mensualité, coût total et tableau d'amortissement, en 4 modes (échéances constantes, amortissement constant, intérêt simple, in fine)
- **Capacité d'emprunt** : capital empruntable pour une mensualité donnée
- **Quotité cessible** : prêt maximum selon le salaire, le taux d'endettement et les crédits déjà en cours
- **Salaire requis** : salaire net minimum pour obtenir un crédit donné

**Court terme**
- **Avances ou placements** (maturité en mois) :
  - *Avance* : intérêts capitalisés chaque mois, X × (1 + i)ⁿ, ou intérêts simples, remboursés avec le capital à l'échéance ; taux effectif affiché en mode capitalisé
  - *Placement* : intérêts capitalisés (5 fréquences), valeur finale et taux effectif annuel

Chaque taux d'intérêt se saisit **par mois ou par an** (taux proportionnel : 1,85 %/mois = 22,2 %/an) ; le choix est mémorisé sur le téléphone. Les résultats se recalculent pendant la saisie ; les montants s'affichent avec les espaces des milliers.

## 🚀 Accès Rapide

**URL:** <https://ainarafely-web.github.io/Solidis-calculator/>

### Sur iPhone

1. Ouvrez le lien dans Safari
1. Appuyez sur le bouton **Partage** (carré avec flèche)
1. Sélectionnez **« Ajouter à l’écran d’accueil »**
1. L’app apparaît sur votre écran d’accueil

### Sur Android/Bureau

- Ouvrez directement l’URL dans votre navigateur
- L’app est responsive et fonctionne sur tous les appareils

## ⚙️ Utilisation

### Échéancier

1. Entrez le **montant du prêt** en MGA
1. Entrez le **taux annuel** (%)
1. Entrez la **durée** en mois
1. Sélectionnez le **type de calcul** (défaut : Échéances constantes)
1. Appuyez sur **« Calculer l’Échéancier »**
1. Le tableau détaillé s’affiche → Cliquez sur **« Afficher le calendrier »**

### Intérêts Capitalisés

1. Entrez le **montant principal** en MGA
1. Entrez le **taux annuel** (%)
1. Entrez la **période** en années
1. Sélectionnez la **fréquence de capitalisation**
1. Appuyez sur **« Calculer les Intérêts »**

### Calcul Inverse

1. Entrez le **montant du crédit demandé** en MGA
1. Entrez le **taux annuel** et la **durée**
1. Entrez la **quotité cessible** (exemple : 50%)
1. Appuyez sur **« Calculer le Salaire Requis »**
1. Le salaire minimum et net disponible s’affichent

## 📱 Caractéristiques

✅ **Responsive** - Fonctionne sur tous les appareils (iPhone, tablette, desktop)  
✅ **Hors ligne** - Aucune connexion internet requise après chargement  
✅ **Sécurisé** - Pas de serveur, tous les calculs se font localement  
✅ **Rapide** - Résultats instantanés  
✅ **Multilingue** - Interface en français  
✅ **Sans installation** - Accès direct via le navigateur

## 💡 Formules Utilisées

### Échéances Constantes

```
M = P × [r(1+r)^n] / [(1+r)^n - 1]

Où:
M = Mensualité
P = Principal (montant du prêt)
r = Taux mensuel (taux annuel / 12)
n = Nombre de mois
```

### Intérêts Composés

```
A = P(1 + r/n)^(nt)

Où:
A = Montant final
P = Principal
r = Taux annuel
n = Fréquence de capitalisation par an
t = Temps en années
```

## 📋 Spécifications Techniques

- **Langage** : HTML5, CSS3, JavaScript (Vanilla)
- **Framework** : Aucun - Code pur et léger
- **Taille** : ~32 KB
- **Dépendances** : Aucune
- **Navigateurs** : Tous les navigateurs modernes
- **Devises** : MGA (Ariary malgache)

## 📞 Contact & Support

Pour toute question ou suggestion d’amélioration, contactez l’équipe SOLIDIS.

## 📄 Licence

MIT License - Libre d’utilisation et de modification

## 🔄 Historique des Versions

### v2.0 (10 décembre 2026)

- Application réunie en une seule page avec menu d'accueil, aux couleurs et au logo SOLIDIS
- Ajout de la capacité d'emprunt et de la quotité cessible (avec crédits en cours)
- Calcul automatique pendant la saisie

### v1.0 (27 Mai 2026)

- ✅ Échéancier avec 4 modes de calcul
- ✅ Intérêts capitalisés avec 5 fréquences
- ✅ Calcul inverse pour estimation salariale
- ✅ Interface optimisée pour iPhone
- ✅ Tableau détaillé exportable

-----

**Développé pour SOLIDIS - Fonds de Garantie de Madagascar**