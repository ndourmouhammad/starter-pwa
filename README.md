# 🚀 Starter PWA - Vue 3 + PWA

Une Progressive Web App (PWA) de démonstration créée avec Vue 3 et Vue CLI pour l'apprentissage des technologies PWA.

## ✨ Fonctionnalités

- **📱 Installable** : Peut être installée comme une application native
- **📶 Hors-ligne** : Fonctionne sans connexion internet
- **⚡ Rapide** : Chargement optimisé et mise en cache
- **🎨 Responsive** : S'adapte à tous les écrans
- **🔒 Sécurisée** : Utilise HTTPS obligatoirement

## 🛠️ Technologies utilisées

- **Vue 3** : Framework JavaScript progressif
- **Vue CLI** : Outil de développement Vue.js
- **PWA Plugin** : Support Progressive Web App
- **Service Worker** : Cache et gestion hors-ligne
- **Web App Manifest** : Métadonnées de l'application

## 🚀 Installation et démarrage

### Prérequis
- Node.js (version 14 ou supérieure)
- npm ou yarn

### Installation
```bash
# Cloner le projet
git clone [url-du-repo]
cd starter-pwa

# Installer les dépendances
npm install

# Démarrer le serveur de développement
npm run serve
```

### Build pour la production
```bash
# Construire le projet
npm run build

# Prévisualiser la build
npm run preview
```

## 📁 Structure du projet

```
starter-pwa/
├── public/                    # Fichiers statiques
│   ├── manifest.json         # Manifeste PWA
│   ├── index.html           # Page HTML principale
│   └── img/icons/           # Icônes PWA
├── src/                      # Code source Vue
│   ├── components/          # Composants Vue
│   ├── views/              # Pages/Vues
│   │   ├── HomeView.vue    # Page d'accueil
│   │   ├── AboutView.vue   # Page À propos
│   │   └── PwaInfoView.vue # Page infos PWA
│   ├── router/             # Configuration du routeur
│   ├── assets/             # Assets (images, styles)
│   ├── App.vue             # Composant racine
│   ├── main.js             # Point d'entrée
│   └── registerServiceWorker.js # Service Worker PWA
├── package.json             # Dépendances et scripts
├── vue.config.js           # Configuration Vue CLI
├── DOCUMENTATION_PWA.md    # Documentation complète
└── GUIDE_TEST_PWA.md       # Guide de test PWA
```

## 🧪 Tests PWA

### Tests d'installation
1. Ouvrez l'application dans Chrome
2. Attendez l'icône d'installation dans la barre d'adresse
3. Cliquez pour installer l'application

### Tests hors-ligne
1. Ouvrez les DevTools (F12)
2. Allez dans l'onglet "Network"
3. Cochez "Offline"
4. Rechargez la page et testez la navigation

### Tests de performance
1. Ouvrez les DevTools
2. Allez dans l'onglet "Application"
3. Vérifiez "Service Workers" et "Manifest"

## 📱 Fonctionnalités PWA

### Manifeste personnalisé
- Nom et description de l'application
- Couleurs du thème (#4A90E2)
- Icônes de différentes tailles
- Configuration d'installation

### Service Worker
- Cache automatique des ressources
- Gestion hors-ligne
- Mise à jour automatique

### Interface utilisateur
- Design moderne et responsive
- Indicateur de statut en ligne/hors-ligne
- Bouton d'installation PWA
- Navigation intuitive

## 🔧 Configuration

### Manifeste PWA
Le fichier `public/manifest.json` contient :
- Métadonnées de l'application
- Configuration d'installation
- Icônes et couleurs
- Paramètres d'affichage

### Service Worker
Le fichier `src/registerServiceWorker.js` gère :
- Enregistrement du Service Worker
- Gestion du cache
- Notifications de mise à jour

## 📚 Documentation

- **DOCUMENTATION_PWA.md** : Documentation complète du projet
- **GUIDE_TEST_PWA.md** : Guide de test détaillé
- **README.md** : Ce fichier

## 🎯 Objectifs d'apprentissage

Ce projet permet de comprendre :
- ✅ Ce qu'est une PWA et ses avantages
- ✅ Créer un projet Vue 3 avec support PWA
- ✅ Explorer le manifeste et service worker
- ✅ Modifier le manifeste et personnaliser l'icône et couleurs
- ✅ Tester le mode hors-ligne et installation

## 🚀 Déploiement

Pour déployer en production :
1. Construire le projet : `npm run build`
2. Servir les fichiers statiques avec HTTPS
3. Vérifier que le Service Worker fonctionne
4. Tester l'installation PWA

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à :
- Signaler des bugs
- Proposer des améliorations
- Ajouter de nouvelles fonctionnalités

## 📄 Licence

Ce projet est créé pour l'apprentissage des PWA avec Vue 3.

---

**Créé avec ❤️ pour l'apprentissage des PWA avec Vue CLI**
