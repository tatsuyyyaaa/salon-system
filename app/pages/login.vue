<template>
  <v-card class="elegance-login-card" elevation="0">
    <!-- Decorative header -->
    <div class="card-header">
      <div class="header-icon">
        <v-icon icon="mdi-lock-outline" color="#8e24aa" size="32" />
      </div>
      <h2 class="card-title">Welcome Back</h2>
      <p class="card-subtitle">Sign in to your salon management dashboard</p>
    </div>

    <!-- Login Form -->
    <v-form @submit.prevent="handleLogin" class="login-form">
      <!-- Email Field -->
      <div class="input-group">
        <v-text-field
          v-model="email"
          label="Email Address"
          variant="outlined"
          type="email"
          density="comfortable"
          color="deep-purple-darken-2"
          bg-color="white"
          hide-details="auto"
          :rules="[rules.required, rules.email]"
          rounded="lg"
          class="input-field"
        >
          <template #prepend-inner>
            <v-icon icon="mdi-email-outline" color="grey-darken-1" />
          </template>
        </v-text-field>
      </div>

      <!-- Password Field -->
      <div class="input-group">
        <v-text-field
          v-model="password"
          label="Password"
          variant="outlined"
          :type="showPassword ? 'text' : 'password'"
          density="comfortable"
          color="deep-purple-darken-2"
          bg-color="white"
          hide-details="auto"
          :rules="[rules.required, rules.minLength]"
          rounded="lg"
          class="input-field"
        >
          <template #prepend-inner>
            <v-icon icon="mdi-lock-outline" color="grey-darken-1" />
          </template>
          <template #append-inner>
            <v-btn
              icon
              variant="text"
              size="small"
              @click="showPassword = !showPassword"
              class="password-toggle"
            >
              <v-icon :icon="showPassword ? 'mdi-eye-off' : 'mdi-eye'" color="grey-darken-2" size="20" />
            </v-btn>
          </template>
        </v-text-field>
      </div>

      <!-- Remember & Forgot -->
      <div class="form-options">
        <v-checkbox
          v-model="rememberMe"
          label="Remember me"
          color="deep-purple-darken-2"
          density="compact"
          hide-details
        />
        <a href="#" class="forgot-link" @click.prevent="forgotPassword">
          Forgot password?
        </a>
      </div>

      <!-- Login Button -->
      <v-btn
        type="submit"
        color="deep-purple-darken-2"
        size="large"
        block
        class="login-button"
        rounded="lg"
        :loading="loading"
      >
        <v-icon left>mdi-login-variant</v-icon>
        Sign In
      </v-btn>
    </v-form>
  </v-card>
</template>

<script setup>
definePageMeta({
  layout: 'login'
})

import { ref } from 'vue'

const router = useRouter()
const email = ref('')
const password = ref('')
const showPassword = ref(false)
const rememberMe = ref(false)
const loading = ref(false)

const rules = {
  required: value => !!value || 'Required',
  email: value => /.+@.+\..+/.test(value) || 'Valid email required',
  minLength: value => value.length >= 6 || 'Min 6 characters'
}

const handleLogin = async () => {
  loading.value = true
  
  // Optional: Store session if remember me is checked
  if (rememberMe.value && email.value) {
    localStorage.setItem('salon_user', JSON.stringify({
      email: email.value,
      timestamp: new Date().toISOString()
    }))
  }
  
  // Always navigate to dashboard
  setTimeout(() => {
    router.push('/dashboard')
    loading.value = false
  }, 800)
}

const forgotPassword = () => {
  alert('Password reset feature would send an email to your registered address.')
}
</script>

<style scoped>
.elegance-login-card {
  border-radius: 24px !important;
  padding: 48px 40px;
  border: 1px solid rgba(142, 36, 170, 0.1);
  box-shadow: 0 20px 60px rgba(142, 36, 170, 0.1) !important;
  background: white;
}

.card-header {
  text-align: center;
  margin-bottom: 40px;
}

.header-icon {
  width: 64px;
  height: 64px;
  border-radius: 16px;
  background: linear-gradient(135deg, rgba(142, 36, 170, 0.1) 0%, rgba(171, 71, 188, 0.2) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 20px;
}

.card-title {
  font-size: 2rem;
  font-weight: 700;
  color: #4a148c;
  margin-bottom: 8px;
}

.card-subtitle {
  font-size: 1rem;
  color: #6a1b9a;
  opacity: 0.7;
}

/* Form Styles */
.login-form {
  width: 100%;
}

.input-group {
  margin-bottom: 24px;
}

.input-field :deep(.v-field) {
  background: #f9f5ff !important;
  border: 2px solid #e8e3f7 !important;
  transition: all 0.3s ease;
}

.input-field :deep(.v-field:hover),
.input-field :deep(.v-field.v-field--focused) {
  border-color: #8e24aa !important;
  box-shadow: 0 4px 12px rgba(142, 36, 170, 0.1) !important;
}

.password-toggle {
  margin-right: 8px;
}

.form-options {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 32px;
}

.form-options :deep(.v-checkbox .v-label) {
  color: #6a1b9a !important;
  font-size: 0.9rem;
}

.forgot-link {
  color: #8e24aa;
  text-decoration: none;
  font-size: 0.9rem;
  transition: all 0.3s;
}

.forgot-link:hover {
  color: #4a148c;
  text-decoration: underline;
}

.login-button {
  background: linear-gradient(135deg, #8e24aa 0%, #ab47bc 100%) !important;
  color: white !important;
  height: 52px !important;
  font-weight: 600 !important;
  letter-spacing: 0.5px !important;
  margin-bottom: 24px;
  transition: all 0.3s !important;
}

.login-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(142, 36, 170, 0.3) !important;
}

/* Responsive */
@media (max-width: 600px) {
  .elegance-login-card {
    padding: 32px 24px;
    margin: 0 20px;
  }
  
  .card-title {
    font-size: 1.8rem;
  }
  
  .form-options {
    flex-direction: column;
    align-items: flex-start;
    gap: 12px;
  }
}
</style>