<template>
  <div class="home">
    <div class="hero-section">
      <div class="hero-content">
        <h1 class="hero-title">🚀 Starter PWA</h1>
        <p class="hero-subtitle">
          Votre première Progressive Web App avec Vue 3
        </p>
        <div class="hero-buttons">
          <router-link to="/pwa-info" class="hero-btn primary">
            📱 Découvrir les fonctionnalités PWA
          </router-link>
          <button
            @click="installPWA"
            v-if="showInstallPrompt"
            class="hero-btn secondary"
          >
            📲 Installer l'application
          </button>
        </div>
      </div>
      <div class="hero-image">
        <div class="pwa-preview">
          <div class="phone-frame">
            <div class="phone-screen">
              <div class="app-header">
                <div class="status-bar">
                  <span>9:41</span>
                  <div class="status-icons">
                    <span>📶</span>
                    <span>🔋</span>
                  </div>
                </div>
              </div>
              <div class="app-content">
                <h3>Starter PWA</h3>
                <p>Vue 3 + PWA</p>
                <div class="app-status">🟢 En ligne</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="features-section">
      <h2>✨ Fonctionnalités PWA</h2>
      <div class="features-grid">
        <div class="feature-item">
          <div class="feature-icon">📱</div>
          <h3>Installable</h3>
          <p>
            Installez cette app comme une application native sur votre appareil
          </p>
        </div>
        <div class="feature-item">
          <div class="feature-icon">📶</div>
          <h3>Hors-ligne</h3>
          <p>Fonctionne même sans connexion internet grâce au Service Worker</p>
        </div>
        <div class="feature-item">
          <div class="feature-icon">⚡</div>
          <h3>Rapide</h3>
          <p>Chargement optimisé et mise en cache pour une expérience fluide</p>
        </div>
        <div class="feature-item">
          <div class="feature-icon">🎨</div>
          <h3>Responsive</h3>
          <p>S'adapte parfaitement à tous les écrans et appareils</p>
        </div>
      </div>
    </div>

    <div class="tech-section">
      <h2>🛠️ Technologies utilisées</h2>
      <div class="tech-grid">
        <div class="tech-item">
          <div class="tech-icon">⚡</div>
          <h3>Vue 3</h3>
          <p>Framework JavaScript progressif</p>
        </div>
        <div class="tech-item">
          <div class="tech-icon">⚙️</div>
          <h3>Vue CLI</h3>
          <p>Outil de développement Vue.js</p>
        </div>
        <div class="tech-item">
          <div class="tech-icon">🔧</div>
          <h3>PWA Plugin</h3>
          <p>Support Progressive Web App</p>
        </div>
        <div class="tech-item">
          <div class="tech-icon">🎯</div>
          <h3>Service Worker</h3>
          <p>Cache et gestion hors-ligne</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "HomeView",
  data() {
    return {
      showInstallPrompt: false,
      deferredPrompt: null,
    };
  },
  mounted() {
    window.addEventListener("beforeinstallprompt", this.handleInstallPrompt);
  },
  beforeUnmount() {
    window.removeEventListener("beforeinstallprompt", this.handleInstallPrompt);
  },
  methods: {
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
  },
};
</script>

<style scoped>
.home {
  max-width: 1200px;
  margin: 0 auto;
}

.hero-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  align-items: center;
  margin-bottom: 4rem;
  padding: 2rem;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
}

.hero-content {
  text-align: left;
}

.hero-title {
  font-size: 3rem;
  font-weight: bold;
  color: #4a90e2;
  margin-bottom: 1rem;
  line-height: 1.2;
}

.hero-subtitle {
  font-size: 1.2rem;
  color: #666;
  margin-bottom: 2rem;
  line-height: 1.5;
}

.hero-buttons {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.hero-btn {
  padding: 1rem 2rem;
  border-radius: 30px;
  text-decoration: none;
  font-weight: bold;
  font-size: 1rem;
  transition: all 0.3s ease;
  border: none;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
}

.hero-btn.primary {
  background: #4a90e2;
  color: white;
}

.hero-btn.primary:hover {
  background: #357abd;
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(74, 144, 226, 0.4);
}

.hero-btn.secondary {
  background: rgba(74, 144, 226, 0.1);
  color: #4a90e2;
  border: 2px solid #4a90e2;
}

.hero-btn.secondary:hover {
  background: #4a90e2;
  color: white;
  transform: translateY(-3px);
}

.hero-image {
  display: flex;
  justify-content: center;
  align-items: center;
}

.pwa-preview {
  perspective: 1000px;
}

.phone-frame {
  width: 200px;
  height: 400px;
  background: #333;
  border-radius: 25px;
  padding: 8px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  transform: rotateY(-15deg) rotateX(5deg);
  transition: transform 0.3s ease;
}

.phone-frame:hover {
  transform: rotateY(-10deg) rotateX(2deg);
}

.phone-screen {
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 18px;
  padding: 1rem;
  color: white;
  display: flex;
  flex-direction: column;
}

.status-bar {
  display: flex;
  justify-content: space-between;
  font-size: 0.8rem;
  margin-bottom: 2rem;
}

.status-icons {
  display: flex;
  gap: 0.5rem;
}

.app-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}

.app-content h3 {
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
}

.app-content p {
  font-size: 0.9rem;
  opacity: 0.8;
  margin-bottom: 1rem;
}

.app-status {
  background: rgba(255, 255, 255, 0.2);
  padding: 0.5rem 1rem;
  border-radius: 15px;
  font-size: 0.8rem;
}

.features-section {
  margin-bottom: 4rem;
}

.features-section h2 {
  text-align: center;
  font-size: 2.5rem;
  color: #4a90e2;
  margin-bottom: 3rem;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.feature-item {
  background: rgba(255, 255, 255, 0.95);
  padding: 2rem;
  border-radius: 15px;
  text-align: center;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
}

.feature-item:hover {
  transform: translateY(-5px);
}

.feature-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.feature-item h3 {
  color: #4a90e2;
  font-size: 1.3rem;
  margin-bottom: 1rem;
}

.feature-item p {
  color: #666;
  line-height: 1.5;
}

.tech-section {
  margin-bottom: 4rem;
}

.tech-section h2 {
  text-align: center;
  font-size: 2.5rem;
  color: #4a90e2;
  margin-bottom: 3rem;
}

.tech-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 2rem;
}

.tech-item {
  background: rgba(255, 255, 255, 0.95);
  padding: 2rem;
  border-radius: 15px;
  text-align: center;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
}

.tech-item:hover {
  transform: translateY(-3px);
}

.tech-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.tech-item h3 {
  color: #4a90e2;
  font-size: 1.2rem;
  margin-bottom: 0.5rem;
}

.tech-item p {
  color: #666;
  font-size: 0.9rem;
}

@media (max-width: 768px) {
  .hero-section {
    grid-template-columns: 1fr;
    text-align: center;
  }

  .hero-title {
    font-size: 2rem;
  }

  .hero-buttons {
    justify-content: center;
  }

  .features-grid,
  .tech-grid {
    grid-template-columns: 1fr;
  }
}
</style>
