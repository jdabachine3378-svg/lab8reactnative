# Application React Native - Écran Welcome

Cette application React Native affiche un écran Welcome avec un en-tête horizontal contenant le logo et le nom de l'application.

## Fonctionnalités

- En-tête horizontal avec logo et nom de l'application
- Logo redimensionné et légèrement arrondi
- Palette de couleurs personnalisée :
  - Orange : #EE9972 (en-tête)
  - Gris clair : #EDEFEE (fond)
  - Noir : #000000 (texte)
  - Blanc : #FFFFFF

## Prérequis

Avant de commencer, assurez-vous d'avoir installé :

- Node.js (version 14 ou supérieure)
- npm ou yarn
- Expo CLI (`npm install -g expo-cli`)
- Expo Go sur votre téléphone (pour tester sur appareil réel)

## Installation

1. Installez les dépendances :
```bash
npm install
```

2. Créez un dossier `assets` à la racine du projet et ajoutez votre logo nommé `logo.png`

3. Lancez l'application :
```bash
npm start
```

## Utilisation

- Appuyez sur `a` pour ouvrir sur Android
- Appuyez sur `i` pour ouvrir sur iOS
- Scannez le QR code avec l'application Expo Go sur votre téléphone

## Structure du projet

```
.
├── App.js          # Composant principal avec l'écran Welcome
├── package.json    # Dépendances du projet
├── README.md       # Ce fichier
└── assets/         # Dossier contenant les images (logo.png)
    └── logo.png    # Logo de l'application
```

## Personnalisation

### Changer le nom de l'application

Modifiez la propriété `appName` dans le composant `App.js` :

```javascript
<Text style={styles.appName}>Votre Nom d'Application</Text>
```

### Changer le logo

Remplacez le fichier `assets/logo.png` par votre propre logo.

### Modifier les couleurs

Les couleurs sont définies dans l'objet `styles` du fichier `App.js`. Vous pouvez les modifier selon vos besoins.

## Notes

- Assurez-vous que le fichier logo.png existe dans le dossier `assets/`
- Le logo est configuré avec un `borderRadius: 10` pour un effet légèrement arrondi
- Les dimensions du logo sont définies à 50x50 pixels

