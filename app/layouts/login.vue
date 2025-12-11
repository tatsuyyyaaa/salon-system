<template>
  <v-app>
    <v-main class="salon-login-bg">
      <!-- Elegant background pattern -->
      <div class="bg-pattern">
        <div class="pattern-circle" v-for="i in 8" :key="i" :style="getCircleStyle(i)"></div>
      </div>

      <!-- Floating beauty elements -->
      <div class="beauty-elements">
        <v-icon icon="mdi-scissors" class="floating-icon" :style="{ left: '10%', animationDelay: '0s' }" />
        <v-icon icon="mdi-spa" class="floating-icon" :style="{ left: '25%', animationDelay: '1s' }" />
        <v-icon icon="mdi-hair-dryer" class="floating-icon" :style="{ left: '40%', animationDelay: '2s' }" />
        <v-icon icon="mdi-mirror" class="floating-icon" :style="{ left: '55%', animationDelay: '0.5s' }" />
        <v-icon icon="mdi-lotion" class="floating-icon" :style="{ left: '70%', animationDelay: '1.5s' }" />
        <v-icon icon="mdi-palette" class="floating-icon" :style="{ left: '85%', animationDelay: '2.5s' }" />
      </div>

      <div class="login-container">
        <!-- Left Panel - Salon Showcase -->
        <div class="showcase-panel">
          <div class="salon-brand">
            <div class="brand-logo">
              <v-icon icon="mdi-diamond-stone" size="48" color="#8e24aa" />
            </div>
            <h1 class="salon-name">Élégance</h1>
            <p class="salon-tagline">Premium Salon Management</p>
          </div>

          <div class="features-grid">
            <div v-for="feature in features" :key="feature.title" class="feature-item">
              <div class="feature-icon">
                <v-icon :icon="feature.icon" size="24" />
              </div>
              <div class="feature-content">
                <h4 class="feature-title">{{ feature.title }}</h4>
                <p class="feature-desc">{{ feature.description }}</p>
              </div>
            </div>
          </div>

          <!-- Salon Stats -->
          <div class="salon-stats">
            <v-card variant="flat" color="rgba(255, 255, 255, 0.1)" class="stats-card">
              <div class="d-flex justify-space-between">
                <div class="stat-item">
                  <div class="stat-number">50+</div>
                  <div class="stat-label">Happy Clients</div>
                </div>
                <div class="stat-divider"></div>
                <div class="stat-item">
                  <div class="stat-number">15</div>
                  <div class="stat-label">Services</div>
                </div>
                <div class="stat-divider"></div>
                <div class="stat-item">
                  <div class="stat-number">8</div>
                  <div class="stat-label">Expert Staff</div>
                </div>
              </div>
            </v-card>
          </div>
        </div>

        <!-- Right Panel - Login Form -->
        <div class="form-panel">
          <div class="form-wrapper">
            <slot />
          </div>
        </div>
      </div>

      <!-- Footer -->
      <div class="login-footer">
        <div class="footer-content">
          <v-icon icon="mdi-copyright" size="14" /> 2024 Élégance Salon Management
          <span class="divider">•</span>
          <a href="#" class="footer-link">Privacy Policy</a>
          <span class="divider">•</span>
          <a href="#" class="footer-link">Terms of Service</a>
        </div>
      </div>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref } from 'vue'

const features = ref([
  { icon: 'mdi-calendar-clock', title: 'Appointment Booking', description: 'Schedule & manage client appointments' },
  { icon: 'mdi-account-group', title: 'Client Management', description: 'Track client preferences & history' },
  { icon: 'mdi-cash-register', title: 'Billing & Payments', description: 'Process payments & generate invoices' },
  { icon: 'mdi-chart-timeline', title: 'Analytics Dashboard', description: 'Monitor salon performance metrics' }
])

const getCircleStyle = (index) => {
  const size = 60 + (index % 3) * 40
  const top = 10 + (index * 12) % 80
  const left = 5 + (index * 15) % 90
  const opacity = 0.05 + (index % 5) * 0.02
  
  return {
    width: `${size}px`,
    height: `${size}px`,
    top: `${top}%`,
    left: `${left}%`,
    opacity: opacity
  }
}
</script>

<style scoped>
.salon-login-bg {
  min-height: 100vh;
  background: linear-gradient(135deg, #f9f5ff 0%, #f0ebfa 50%, #e8e3f7 100%);
  position: relative;
  overflow: hidden;
}

/* Background pattern */
.bg-pattern {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.pattern-circle {
  position: absolute;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(142, 36, 170, 0.1) 0%, rgba(171, 71, 188, 0.05) 100%);
  filter: blur(20px);
}

/* Floating beauty icons */
.beauty-elements {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 1;
}

.floating-icon {
  position: absolute;
  font-size: 32px;
  color: rgba(142, 36, 170, 0.15);
  animation: floatUp 8s infinite ease-in-out;
  top: -50px;
}

@keyframes floatUp {
  0%, 100% { transform: translateY(0) rotate(0deg); opacity: 0.2; }
  50% { transform: translateY(100vh) rotate(180deg); opacity: 0.8; }
}

/* Main container */
.login-container {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  min-height: 100vh;
  max-width: 1400px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}

/* Left Showcase Panel */
.showcase-panel {
  padding: 60px 40px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.salon-brand {
  text-align: center;
  margin-bottom: 60px;
}

.brand-logo {
  width: 80px;
  height: 80px;
  border-radius: 20px;
  background: linear-gradient(135deg, rgba(142, 36, 170, 0.1) 0%, rgba(171, 71, 188, 0.2) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 24px;
  border: 2px solid rgba(142, 36, 170, 0.2);
}

.salon-name {
  font-size: 3.5rem;
  font-weight: 800;
  color: #4a148c;
  margin-bottom: 8px;
  letter-spacing: -0.5px;
}

.salon-tagline {
  font-size: 1.1rem;
  color: #6a1b9a;
  opacity: 0.8;
  font-weight: 400;
  letter-spacing: 1px;
}

/* Features Grid */
.features-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
  margin-bottom: 40px;
}

.feature-item {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 20px;
  background: rgba(255, 255, 255, 0.7);
  border-radius: 16px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  transition: all 0.3s ease;
}

.feature-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(142, 36, 170, 0.1);
  border-color: rgba(142, 36, 170, 0.2);
}

.feature-icon {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  background: linear-gradient(135deg, #8e24aa 0%, #ab47bc 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.feature-icon .v-icon {
  color: white;
}

.feature-content {
  flex: 1;
}

.feature-title {
  font-size: 1rem;
  font-weight: 600;
  color: #4a148c;
  margin-bottom: 4px;
}

.feature-desc {
  font-size: 0.85rem;
  color: #6a1b9a;
  opacity: 0.8;
  line-height: 1.4;
}

/* Salon Stats */
.salon-stats {
  margin-top: auto;
}

.stats-card {
  backdrop-filter: blur(10px);
  background: rgba(255, 255, 255, 0.5) !important;
  border: 1px solid rgba(255, 255, 255, 0.3) !important;
  padding: 20px;
}

.stat-item {
  text-align: center;
  flex: 1;
}

.stat-number {
  font-size: 1.8rem;
  font-weight: 800;
  color: #4a148c;
  line-height: 1;
}

.stat-label {
  font-size: 0.75rem;
  color: #6a1b9a;
  opacity: 0.8;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-top: 4px;
}

.stat-divider {
  width: 1px;
  background: rgba(142, 36, 170, 0.2);
  margin: 0 20px;
}

/* Form Panel */
.form-panel {
  background: white;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px;
  border-left: 1px solid rgba(0, 0, 0, 0.05);
}

.form-wrapper {
  width: 100%;
  max-width: 420px;
}

/* Footer */
.login-footer {
  position: absolute;
  bottom: 20px;
  left: 0;
  width: 100%;
  text-align: center;
  z-index: 2;
  color: #6a1b9a;
  opacity: 0.6;
  font-size: 0.85rem;
}

.footer-content {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
}

.footer-link {
  color: #6a1b9a;
  text-decoration: none;
  transition: opacity 0.3s;
}

.footer-link:hover {
  opacity: 1;
  text-decoration: underline;
}

.divider {
  opacity: 0.4;
}

/* Responsive */
@media (max-width: 1024px) {
  .login-container {
    grid-template-columns: 1fr;
  }
  
  .form-panel {
    border-left: none;
    border-top: 1px solid rgba(0, 0, 0, 0.05);
  }
  
  .showcase-panel {
    padding: 40px 20px;
  }
  
  .salon-name {
    font-size: 2.5rem;
  }
}

@media (max-width: 768px) {
  .features-grid {
    grid-template-columns: 1fr;
  }
  
  .footer-content {
    flex-direction: column;
    gap: 8px;
  }
  
  .stat-divider {
    display: none;
  }
}
</style>