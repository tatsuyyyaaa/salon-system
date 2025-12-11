<template>
  <v-app>
    <!-- Top Bar - Modern Minimalist -->
    <v-app-bar elevation="0" color="white" class="salon-header" height="72">
      <template #prepend>
        <v-btn icon variant="text" @click="drawer = !drawer" class="menu-btn">
          <v-icon color="grey-darken-3">mdi-menu</v-icon>
        </v-btn>
      </template>

      <!-- Centered Logo & Brand -->
      <div class="d-flex align-center justify-center flex-grow-1 brand-section">
        <div class="d-flex align-center">
          <div class="logo-ornament">
            <v-icon color="deep-purple-darken-2" size="28">mdi-diamond-stone</v-icon>
          </div>
          <div class="ml-3">
            <div class="brand-name">ÉLÉGANCE</div>
            <div class="brand-tagline">SALON STUDIO</div>
          </div>
        </div>
      </div>

      <template #append>
        <!-- Modern Profile Menu -->
        <div class="profile-wrapper">
          <v-menu location="bottom end" offset="10">
            <template #activator="{ props }">
              <div class="profile-activator" v-bind="props">
                <div class="avatar-wrapper">
                  <v-avatar size="44" class="profile-avatar">
                    <v-img src="https://api.dicebear.com/7.x/avataaars/svg?seed=salon-manager" />
                  </v-avatar>
                  <div class="status-indicator"></div>
                </div>
                <div class="profile-text ml-3">
                  <div class="profile-name">Emma Wilson</div>
                  <div class="profile-role">Studio Manager</div>
                </div>
                <v-icon size="20" color="grey-darken-2" class="ml-2">mdi-chevron-down</v-icon>
              </div>
            </template>

            <v-card width="260" class="modern-profile-card" elevation="8">
              <v-list class="py-2">
                <v-list-item>
                  <template #prepend>
                    <v-avatar size="48" class="mr-3">
                      <v-img src="https://api.dicebear.com/7.x/avataaars/svg?seed=salon-manager" />
                    </v-avatar>
                  </template>
                  <v-list-item-title class="font-weight-bold text-body-1">
                    Emma Wilson
                  </v-list-item-title>
                  <v-list-item-subtitle class="text-caption">
                    emma@elegance.com
                  </v-list-item-subtitle>
                </v-list-item>

                <v-divider class="my-2" />

                <v-list-item link>
                  <template #prepend>
                    <v-icon size="20">mdi-cog-outline</v-icon>
                  </template>
                  <v-list-item-title>Settings</v-list-item-title>
                </v-list-item>

                <v-list-item link>
                  <template #prepend>
                    <v-icon size="20">mdi-bell-outline</v-icon>
                  </template>
                  <v-list-item-title>Notifications</v-list-item-title>
                  <v-list-item-subtitle class="text-right">
                    <v-chip size="x-small" color="deep-purple">3 new</v-chip>
                  </v-list-item-subtitle>
                </v-list-item>

                <v-divider class="my-2" />

                <v-list-item link @click="logout">
                  <template #prepend>
                    <v-icon size="20" color="grey-darken-1">mdi-logout-variant</v-icon>
                  </template>
                  <v-list-item-title class="text-grey-darken-1">
                    Sign Out
                  </v-list-item-title>
                </v-list-item>
              </v-list>
            </v-card>
          </v-menu>
        </div>
      </template>
    </v-app-bar>

    <!-- Navigation Drawer - Modern Elegant -->
    <v-navigation-drawer
      v-model="drawer"
      width="300"
      color="white"
      :permanent="true"
      class="modern-drawer"
      elevation="2"
    >
      <!-- Drawer Header with Salon Info -->
      <div class="drawer-header pa-4">
        <div class="salon-info">
          <v-avatar size="64" rounded="lg" class="salon-logo">
            <v-img src="https://api.dicebear.com/7.x/avataaars/svg?seed=elegance-salon" />
          </v-avatar>
          <div class="salon-details ml-4">
            <div class="salon-name text-h6 font-weight-bold">Élégance Salon</div>
            <div class="salon-status text-caption">
              <v-chip size="x-small" color="green" class="mr-2">
                <v-icon size="12">mdi-check-circle</v-icon>
                Open
              </v-chip>
              <span class="text-grey">Today 9AM-8PM</span>
            </div>
            <div class="salon-contact text-caption text-grey">
              <v-icon size="14" class="mr-1">mdi-phone</v-icon>
              09123456789
            </div>
          </div>
        </div>
      </div>

      <v-divider class="mx-4" />

      <!-- Navigation Menu - Modern Cards -->
      <v-list nav density="compact" class="pa-4 menu-list">
        <v-list-item
          v-for="item in menuItems"
          :key="item.title"
          :to="item.route"
          :active="currentRoute === item.route"
          class="modern-menu-item mb-2"
          rounded="lg"
          height="52"
        >
          <template #prepend>
            <div class="menu-icon-wrapper" :class="{ active: currentRoute === item.route }">
              <v-icon size="22" :color="currentRoute === item.route ? 'deep-purple-darken-2' : 'grey-darken-2'">
                {{ item.icon }}
              </v-icon>
            </div>
          </template>

          <v-list-item-title 
            :class="[
              'menu-title',
              currentRoute === item.route ? 'text-deep-purple-darken-2 font-weight-bold' : 'text-grey-darken-2'
            ]"
          >
            {{ item.title }}
          </v-list-item-title>

          <template #append v-if="currentRoute === item.route">
            <v-icon size="18" color="deep-purple-darken-2">mdi-chevron-right</v-icon>
          </template>
        </v-list-item>
      </v-list>

      <!-- Empty space at bottom (removed Today's Overview) -->
      <div style="flex: 1;"></div>
    </v-navigation-drawer>

    <!-- Main Content Area -->
    <v-main class="salon-main">
      <div class="content-wrapper">
        <slot />
      </div>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref, computed } from "vue"
import { useRouter, useRoute } from "#app"

const drawer = ref(true)
const router = useRouter()
const route = useRoute()
const currentRoute = computed(() => route.path)

const menuItems = [
  { title: "Dashboard", icon: "mdi-view-dashboard", route: "/dashboard" },
  { title: "Services", icon: "mdi-scissors-cutting", route: "/services" },
  { title: "Inventory", icon: "mdi-warehouse", route: "/inventory" },
  { title: "Transactions", icon: "mdi-cash-register", route: "/transaction" }
]

const logout = () => {
  localStorage.removeItem("salon_token")
  router.push("/login")
}
</script>

<style scoped>
/* Modern Salon Theme */
.salon-header {
  border-bottom: 1px solid #f0f0f0;
  backdrop-filter: blur(10px);
  background: rgba(255, 255, 255, 0.95) !important;
}

.menu-btn {
  background: #f8f9fa !important;
  border-radius: 12px !important;
}

.brand-section {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
}

.logo-ornament {
  width: 44px;
  height: 44px;
  border-radius: 12px;
  background: linear-gradient(135deg, #f3e5f5 0%, #e1bee7 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.brand-name {
  font-size: 1.4rem;
  font-weight: 800;
  color: #4a148c;
  letter-spacing: 1px;
}

.brand-tagline {
  font-size: 0.7rem;
  color: #9e9e9e;
  letter-spacing: 2px;
  text-transform: uppercase;
  font-weight: 500;
}

/* Profile Styles */
.profile-wrapper {
  padding-right: 16px;
}

.profile-activator {
  display: flex;
  align-items: center;
  padding: 8px 16px;
  border-radius: 24px;
  cursor: pointer;
  transition: all 0.3s;
  background: #f8f9fa;
}

.profile-activator:hover {
  background: #eef2f7;
}

.avatar-wrapper {
  position: relative;
}

.profile-avatar {
  border: 3px solid white;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

.status-indicator {
  position: absolute;
  bottom: 2px;
  right: 2px;
  width: 10px;
  height: 10px;
  background: #4caf50;
  border: 2px solid white;
  border-radius: 50%;
}

.profile-text {
  text-align: left;
}

.profile-name {
  font-weight: 600;
  font-size: 0.9rem;
  color: #37474f;
}

.profile-role {
  font-size: 0.75rem;
  color: #78909c;
}

.modern-profile-card {
  border-radius: 20px !important;
}

/* Modern Drawer */
.modern-drawer {
  border-right: 1px solid #f0f0f0;
}

.drawer-header {
  background: linear-gradient(135deg, #f3e5f5 0%, #e1bee7 100%);
}

.salon-info {
  display: flex;
  align-items: center;
}

.salon-logo {
  border: 4px solid white;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.1);
}

.salon-name {
  color: #4a148c;
}

.salon-status {
  margin: 4px 0;
}

/* Menu Items */
.menu-list {
  background: white;
}

.modern-menu-item {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  border: 1px solid transparent;
}

.modern-menu-item:hover {
  background: #f8f9fa !important;
  border-color: #e0e0e0;
  transform: translateX(4px);
}

.modern-menu-item.v-list-item--active {
  background: linear-gradient(90deg, rgba(142, 36, 170, 0.08) 0%, rgba(142, 36, 170, 0.04) 100%) !important;
  border-color: rgba(142, 36, 170, 0.2);
  box-shadow: 0 4px 12px rgba(142, 36, 170, 0.08);
}

.menu-icon-wrapper {
  width: 40px;
  height: 40px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f5f5f5;
  transition: all 0.3s;
}

.menu-icon-wrapper.active {
  background: linear-gradient(135deg, #8e24aa 0%, #ab47bc 100%);
}

.menu-icon-wrapper.active .v-icon {
  color: white !important;
}

.menu-title {
  font-size: 0.95rem;
  letter-spacing: 0.2px;
}

/* Main Content */
.salon-main {
  background: linear-gradient(135deg, #fafafa 0%, #f5f5f5 100%);
  min-height: 100vh;
}

.content-wrapper {
  max-width: 1400px;
  margin: 0 auto;
}
</style>

<style>
/* Global modern salon theme */
.v-btn {
  text-transform: none !important;
  font-weight: 500 !important;
  letter-spacing: 0.2px !important;
}

.v-card {
  border-radius: 16px !important;
  overflow: hidden;
}

.v-list-item {
  border-radius: 12px !important;
}

.v-text-field .v-field {
  border-radius: 12px !important;
}

.v-table {
  border-radius: 16px !important;
  overflow: hidden;
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.06) !important;
}
</style>