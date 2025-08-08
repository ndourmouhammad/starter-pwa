<template>
  <div class="pwa-info">
    <div class="info-card">
      <h2>📱 Informations PWA</h2>
      <p>
        Cette application est une Progressive Web App (PWA) créée avec Vue 3 et
        Vue CLI.
      </p>
    </div>

    <div class="features-grid">
      <div class="feature-card">
        <div class="feature-icon">🚀</div>
        <h3>Installable</h3>
        <p>
          Peut être installée comme une application native sur votre appareil.
        </p>
        <button
          @click="installPWA"
          v-if="showInstallPrompt"
          class="feature-btn"
        >
          Installer l'app
        </button>
      </div>

      <div class="feature-card">
        <div class="feature-icon">📶</div>
        <h3>Hors-ligne</h3>
        <p>Fonctionne même sans connexion internet grâce au Service Worker.</p>
        <div
          class="status-badge"
          :class="{ online: isOnline, offline: !isOnline }"
        >
          {{ isOnline ? "En ligne" : "Hors ligne" }}
        </div>
      </div>

      <div class="feature-card">
        <div class="feature-icon">⚡</div>
        <h3>Rapide</h3>
        <p>Chargement optimisé et mise en cache pour une expérience fluide.</p>
      </div>

      <div class="feature-card">
        <div class="feature-icon">📱</div>
        <h3>Responsive</h3>
        <p>
          S'adapte parfaitement à tous les écrans (mobile, tablette, desktop).
        </p>
      </div>
    </div>

    <div class="pwa-details">
      <h3>🔧 Détails techniques</h3>
      <div class="details-list">
        <div class="detail-item"><strong>Framework:</strong> Vue 3</div>
        <div class="detail-item"><strong>Build Tool:</strong> Vue CLI</div>
        <div class="detail-item"><strong>Service Worker:</strong> Activé</div>
        <div class="detail-item"><strong>Manifest:</strong> Configuré</div>
        <div class="detail-item"><strong>HTTPS:</strong> Requis pour PWA</div>
      </div>
    </div>

    <div class="testing-section">
      <h3>🧪 Tests PWA</h3>
      <div class="test-buttons">
        <button @click="testOffline" class="test-btn">Tester hors-ligne</button>
        <button @click="clearCache" class="test-btn">Vider le cache</button>
        <button @click="showManifest" class="test-btn">
          Voir le manifeste
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "PwaInfoView",
  data() {
    return {
      isOnline: navigator.onLine,
      showInstallPrompt: false,
      deferredPrompt: null,
    };
  },
  mounted() {
    window.addEventListener("online", this.updateOnlineStatus);
    window.addEventListener("offline", this.updateOnlineStatus);
    window.addEventListener("beforeinstallprompt", this.handleInstallPrompt);
  },
  beforeUnmount() {
    window.removeEventListener("online", this.updateOnlineStatus);
    window.removeEventListener("offline", this.updateOnlineStatus);
    window.removeEventListener("beforeinstallprompt", this.handleInstallPrompt);
  },
  methods: {
    updateOnlineStatus() {
      this.isOnline = navigator.onLine;
    },
    handleInstallPrompt(e) {
      e.preventDefault();
      this.deferredPrompt = e;
      this.showInstallPrompt = true;
    },
    async installPWA() {
      if (this.deferredPrompt) {
        this.deferredPrompt.prompt();
        const { outcome } = await this.deferredPrompt.userChoice;
        if (outcome === "accepted") {
          alert("PWA installée avec succès!");
        }
        this.deferredPrompt = null;
        this.showInstallPrompt = false;
      }
    },
    testOffline() {
      alert(
        'Pour tester le mode hors-ligne:\n1. Ouvrez les DevTools (F12)\n2. Allez dans l\'onglet Network\n3. Cochez "Offline"\n4. Rechargez la page'
      );
    },
    clearCache() {
      if ("caches" in window) {
        caches.keys().then((names) => {
          names.forEach((name) => {
            caches.delete(name);
          });
        });
        alert("Cache vidé! Rechargez la page pour voir les changements.");
      }
    },
    showManifest() {
      fetch("/manifest.json")
        .then((response) => response.json())
        .then((manifest) => {
          alert("Manifeste PWA:\n" + JSON.stringify(manifest, null, 2));
        })
        .catch(() => {
          alert("Manifeste non trouvé");
        });
    },
  },
};
</script>

<style scoped>
.pwa-info {
  max-width: 800px;
  margin: 0 auto;
}

.info-card {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 15px;
  padding: 2rem;
  margin-bottom: 2rem;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  text-align: center;
}

.info-card h2 {
  color: #4a90e2;
  margin-bottom: 1rem;
  font-size: 1.8rem;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.feature-card {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 15px;
  padding: 1.5rem;
  text-align: center;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
}

.feature-card:hover {
  transform: translateY(-5px);
}

.feature-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.feature-card h3 {
  color: #4a90e2;
  margin-bottom: 0.5rem;
  font-size: 1.2rem;
}

.feature-card p {
  color: #666;
  line-height: 1.5;
}

.feature-btn {
  background: #4a90e2;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  margin-top: 1rem;
  cursor: pointer;
  font-weight: bold;
  transition: all 0.3s ease;
}

.feature-btn:hover {
  background: #357abd;
  transform: translateY(-2px);
}

.status-badge {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  border-radius: 15px;
  font-size: 0.8rem;
  font-weight: bold;
  margin-top: 1rem;
}

.status-badge.online {
  background: #e8f5e8;
  color: #2e7d32;
}

.status-badge.offline {
  background: #ffebee;
  color: #c62828;
}

.pwa-details {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 15px;
  padding: 2rem;
  margin-bottom: 2rem;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.pwa-details h3 {
  color: #4a90e2;
  margin-bottom: 1rem;
  font-size: 1.5rem;
}

.details-list {
  display: grid;
  gap: 0.5rem;
}

.detail-item {
  padding: 0.5rem;
  background: rgba(74, 144, 226, 0.1);
  border-radius: 8px;
  border-left: 4px solid #4a90e2;
}

.testing-section {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 15px;
  padding: 2rem;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  text-align: center;
}

.testing-section h3 {
  color: #4a90e2;
  margin-bottom: 1rem;
  font-size: 1.5rem;
}

.test-buttons {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

.test-btn {
  background: #4a90e2;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 25px;
  cursor: pointer;
  font-weight: bold;
  transition: all 0.3s ease;
}

.test-btn:hover {
  background: #357abd;
  transform: translateY(-2px);
  box-shadow: 0 4px 10px rgba(74, 144, 226, 0.3);
}

@media (max-width: 768px) {
  .features-grid {
    grid-template-columns: 1fr;
  }

  .test-buttons {
    flex-direction: column;
  }
}
</style>
