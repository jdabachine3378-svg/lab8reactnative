# Dossier Assets

Placez votre fichier logo dans ce dossier.

## Fichier requis

- `logo.png` : Logo de l'application (recommandé : 200x200 pixels ou plus)

## Instructions

1. Ajoutez votre fichier `logo.png` dans ce dossier
2. Le logo sera automatiquement utilisé dans l'en-tête de l'application
3. Le logo sera redimensionné à 50x50 pixels avec des coins légèrement arrondis

## Alternative

Si vous préférez utiliser une image en ligne, modifiez le composant `App.js` :

```javascript
<Image
  source={{ uri: 'https://exemple.com/votre-logo.png' }}
  style={styles.logo}
  resizeMode="contain"
/>
```

