# 🚀 Exercice Pratique : Starter PWA avec Vue CLI

## 📋 Objectifs de l'exercice

1. **Comprendre ce qu'est une PWA et ses avantages**
2. **Créer un projet Vue 3 avec support PWA via Vue CLI**
3. **Explorer le manifeste et service worker**
4. **Modifier le manifeste et personnaliser l'icône et couleurs**
5. **Tester le mode hors-ligne et installation**

---

## 🎯 Étape 1 : Création du projet

### ✅ Projet créé avec succès !

**Configuration choisie :**
- ✅ Vue 3.x
- ✅ PWA (Progressive Web App)
- ✅ Router
- ✅ Babel
- ✅ Linter (Prettier)
- ✅ Lint on save

**Structure du projet :**
```
starter-pwa/
├── public/           # Fichiers statiques (manifest, icônes)
├── src/              # Code source Vue
│   ├── components/   # Composants Vue
│   ├── views/        # Pages/Vues
│   ├── router/       # Configuration du routeur
│   ├── assets/       # Assets (images, styles)
│   ├── App.vue       # Composant racine
│   ├── main.js       # Point d'entrée
│   └── registerServiceWorker.js  # Service Worker PWA
├── package.json      # Dépendances et scripts
└── vue.config.js     # Configuration Vue CLI
```

---

## 🔧 Étape 2 : Exploration des fichiers PWA

### 📁 Fichiers PWA générés automatiquement :

1. **`public/manifest.json`** - Manifeste de l'application
2. **`src/registerServiceWorker.js`** - Enregistrement du Service Worker
3. **Icônes PWA** dans `public/img/`

### 🔍 Prochaines étapes :

1. **Personnaliser le manifeste** (nom, couleurs, icônes)
2. **Modifier les icônes PWA**
3. **Tester l'installation**
4. **Tester le mode hors-ligne**

---

## 📱 Qu'est-ce qu'une PWA ?

**PWA = Progressive Web App**

### ✨ Avantages :
- **Installable** : Peut être installée comme une app native
- **Hors-ligne** : Fonctionne sans connexion internet
- **Rapide** : Chargement optimisé et mise en cache
- **Responsive** : S'adapte à tous les écrans
- **Sécurisée** : Utilise HTTPS obligatoirement

### 🛠️ Technologies PWA :
- **Service Worker** : Cache et gestion hors-ligne
- **Web App Manifest** : Métadonnées de l'app
- **HTTPS** : Sécurité obligatoire
- **Responsive Design** : Adaptation mobile

---

## 🎨 Étape 3 : Personnalisation du Manifeste

**Fichier à modifier :** `public/manifest.json`

**Éléments à personnaliser :**
- Nom de l'application
- Couleurs du thème
- Icônes de différentes tailles
- Description
- Catégorie

---

## 🧪 Étape 4 : Tests PWA

### Tests à effectuer :
1. **Installation** : Peut-on installer l'app ?
2. **Hors-ligne** : Fonctionne-t-elle sans internet ?
3. **Performance** : Chargement rapide ?
4. **Responsive** : S'adapte-t-elle aux mobiles ?

---

## 📚 Ressources utiles

- [Vue PWA Plugin](https://github.com/vuejs/vue-cli/tree/dev/packages/%40vue/cli-plugin-pwa)
- [Web App Manifest](https://developer.mozilla.org/fr/docs/Web/Manifest)
- [Service Workers](https://developer.mozilla.org/fr/docs/Web/API/Service_Worker_API)
- [PWA Checklist](https://web.dev/pwa-checklist/)

---

## 🚀 Commandes utiles

```bash
# Démarrer le serveur de développement
npm run serve

# Construire pour la production
npm run build

# Lancer les tests
npm run test

# Linter le code
npm run lint
```

---

*Documentation créée pour l'exercice pratique PWA avec Vue CLI*
