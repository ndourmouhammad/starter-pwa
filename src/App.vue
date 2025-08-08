<template>
  <div id="app">
    <!-- Header PWA -->
    <header class="pwa-header">
      <div class="header-content">
        <h1 class="app-title">🚀 Starter PWA</h1>
        <p class="app-subtitle">Vue 3 + PWA</p>
      </div>
      <div class="pwa-status">
        <div
          class="status-indicator"
          :class="{ online: isOnline, offline: !isOnline }"
        >
          {{ isOnline ? "🟢 En ligne" : "🔴 Hors ligne" }}
        </div>
      </div>
    </header>

    <!-- Navigation -->
    <nav class="main-nav">
      <router-link to="/" class="nav-link">
        <span class="nav-icon">🏠</span>
        Accueil
      </router-link>
      <router-link to="/about" class="nav-link">
        <span class="nav-icon">ℹ️</span>
        À propos
      </router-link>
      <router-link to="/pwa-info" class="nav-link">
        <span class="nav-icon">📱</span>
        PWA Info
      </router-link>
    </nav>

    <!-- Contenu principal -->
    <main class="main-content">
      <router-view />
    </main>

    <!-- Footer PWA -->
    <footer class="pwa-footer">
      <p>Starter PWA - Exercice pratique Vue CLI</p>
      <button @click="installPWA" v-if="showInstallPrompt" class="install-btn">
        📱 Installer l'app
      </button>
    </footer>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      isOnline: navigator.onLine,
      showInstallPrompt: false,
      deferredPrompt: null,
    };
  },
  mounted() {
    // Écouter les changements de connectivité
    window.addEventListener("online", this.updateOnlineStatus);
    window.addEventListener("offline", this.updateOnlineStatus);

    // Écouter l'événement d'installation PWA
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
          console.log("PWA installée avec succès!");
        }
        this.deferredPrompt = null;
        this.showInstallPrompt = false;
      }
    },
  },
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: #2c3e50;
}

/* Header PWA */
.pwa-header {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  padding: 1rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header-content {
  text-align: left;
}

.app-title {
  font-size: 1.5rem;
  font-weight: bold;
  color: #4a90e2;
  margin-bottom: 0.25rem;
}

.app-subtitle {
  font-size: 0.9rem;
  color: #666;
}

.pwa-status {
  text-align: right;
}

.status-indicator {
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: bold;
}

.status-indicator.online {
  background: #e8f5e8;
  color: #2e7d32;
}

.status-indicator.offline {
  background: #ffebee;
  color: #c62828;
}

/* Navigation */
.main-nav {
  background: rgba(255, 255, 255, 0.9);
  padding: 1rem;
  display: flex;
  justify-content: center;
  gap: 2rem;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.nav-link {
  text-decoration: none;
  color: #4a90e2;
  font-weight: 500;
  padding: 0.5rem 1rem;
  border-radius: 25px;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.nav-link:hover {
  background: rgba(74, 144, 226, 0.1);
  transform: translateY(-2px);
}

.nav-link.router-link-active {
  background: #4a90e2;
  color: white;
}

.nav-icon {
  font-size: 1.2rem;
}

/* Contenu principal */
.main-content {
  flex: 1;
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

/* Footer */
.pwa-footer {
  background: rgba(255, 255, 255, 0.95);
  padding: 1rem;
  text-align: center;
  margin-top: auto;
}

.install-btn {
  background: #4a90e2;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 25px;
  font-weight: bold;
  cursor: pointer;
  margin-top: 1rem;
  transition: all 0.3s ease;
}

.install-btn:hover {
  background: #357abd;
  transform: translateY(-2px);
  box-shadow: 0 4px 10px rgba(74, 144, 226, 0.3);
}

/* Responsive */
@media (max-width: 768px) {
  .pwa-header {
    flex-direction: column;
    gap: 1rem;
  }

  .main-nav {
    flex-direction: column;
    gap: 0.5rem;
  }

  .nav-link {
    justify-content: center;
  }
}
</style>
