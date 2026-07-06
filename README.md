# 🍽️ StockMaster Restaurant - App Mobile

Gestion des stocks cuisine & bar en temps réel. Application React Native Expo avec persistance locale.

## 🚀 Features

- ✅ Gestion complète des produits (ajout, modification, suppression)
- ✅ Suivi des quantités avec seuils d'alerte
- ✅ Gestion des dates de péremption (DLC)
- ✅ Calcul automatique de la valeur du stock
- ✅ Filtrage par statut (OK, Faible, Rupture, Péremption)
- ✅ Recherche en temps réel
- ✅ Export/Import JSON
- ✅ Sauvegarde locale (AsyncStorage)
- ✅ Interface intuitive et responsive

## 📦 Stack

- **Framework:** React Native + Expo
- **Navigation:** React Navigation (Bottom Tabs + Stack)
- **��tat:** Context API + useReducer
- **Persistance:** AsyncStorage + SQLite (expo-sqlite)
- **UI:** React Native Paper + Custom Styles
- **Date:** date-fns

## 🛠️ Installation

### Prérequis
- Node.js 16+
- npm ou yarn
- Expo CLI: `npm install -g expo-cli`

### Setup local

```bash
# Cloner le repo
git clone https://github.com/nadjimovitch-app/stockmaster-mobile.git
cd stockmaster-mobile

# Installer les dépendances
npm install

# Lancer l'app en développement
npm start
```

## 📱 Lancer l'app

### Sur Android (émulateur ou téléphone)
```bash
npm start
# Appuie sur 'a' pour Android
# Ou scanne le QR code avec ton téléphone Android
```

### Sur iOS (Mac uniquement)
```bash
npm start
# Appuie sur 'i' pour iOS
```

### Sur le web (développement)
```bash
npm start
# Appuie sur 'w' pour web
```

## 📁 Structure du projet

```
stockmaster-mobile/
├── app/
│   ├── (tabs)/
│   │   ├── _layout.tsx           # Navigation Bottom Tabs
│   │   ├── index.tsx              # Écran Stock (liste)
│   │   ├── analytics.tsx           # Écran Statistiques
│   │   └── settings.tsx            # Écran Paramètres
│   ├── _layout.tsx                # Navigation Root Stack
│   ���── product-detail.tsx          # Modal détails produit
├── components/
│   ├── ProductCard.tsx             # Carte produit
│   ├── StatCard.tsx                # Carte statistique
│   ├── StockAlert.tsx              # Alerte stock
│   └── ExpiryBadge.tsx             # Badge péremption
├── context/
│   ├── StockContext.tsx            # Context principal
│   └── useStock.ts                 # Hook personnalisé
├── services/
│   ├── storage.ts                  # AsyncStorage utils
│   ├── database.ts                 # SQLite utils
│   └── export.ts                   # Export/Import JSON
├── constants/
│   ├── colors.ts                   # Thème
│   └── categories.ts               # Catégories produits
├── types/
│   └── index.ts                    # TypeScript types
├── assets/
├── app.json                        # Config Expo
├── package.json
├── tsconfig.json
└── .gitignore
```

## 🎯 Utilisation

### Ajouter un produit
1. Appuie sur le bouton **"➕ Ajouter"**
2. Remplis les infos (nom, catégorie, quantité, prix, etc.)
3. Appuie sur **"Enregistrer"**

### Gérer les quantités
- Utilise les boutons **+/-** dans le tableau
- Validation automatique des seuils

### Exporter tes données
1. Onglet **Paramètres**
2. Appuie sur **"📤 Exporter JSON"**
3. Le fichier se télécharge

### Importer des données
1. Onglet **Paramètres**
2. Appuie sur **"📥 Importer JSON"**
3. Sélectionne ton fichier JSON

## 🎨 Thème

Couleurs inspirées du design original:
- **Accent:** #f59e0b (Amber)
- **Success:** #10b981 (Green)
- **Danger:** #ef4444 (Red)
- **Background:** #0f172a (Dark)
- **Card:** #1e293b (Slate)

## 📝 Notes de développement

### Ajouter une nouvelle catégorie
Modifie `constants/categories.ts`

### Modifier le thème
Modifie `constants/colors.ts`

### Ajouter un nouvel écran
1. Crée le fichier dans `app/`
2. Ajoute la route dans le layout approprié
3. Configure la navigation si besoin

## 🐛 Troubleshooting

**L'app crash au démarrage?**
```bash
rm -rf node_modules package-lock.json
npm install
npm start -c
```

**Erreur "expo-sqlite not installed"?**
```bash
npm install expo-sqlite
```

**Données non sauvegardées?**
Vérifie que AsyncStorage est bien installé:
```bash
npm install @react-native-async-storage/async-storage
```

## 📦 Build & Deployment

### Générer un APK Android
```bash
eas build --platform android --profile preview
```

### Build l'app iOS
```bash
eas build --platform ios --profile preview
```

### Publier sur Expo
```bash
eas submit --platform android
eas submit --platform ios
```

*Nécessite un compte Expo: https://expo.dev*

## 📄 License

MIT

## 👨‍💼 Support

Pour toute question, ouvre une issue sur le repo! 🚀
