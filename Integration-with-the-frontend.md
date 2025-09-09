

Keycloak is a system that is managing the user authentification in the app externally.
There are multiple ways to integrate Keycloak

1. CURRENT: Individual Components that handle login and communication with keycloak
	1. App.vue currently has the authenticated content section and the unauthenticated content section switched for development
2. Plugin Keycloak-vue


I'll help you create comprehensive documentation for integrating Keycloak authentication into your Vue.js app. Based on your current setup, I can see you're using a custom auth implementation with reversed logic for development purposes.

# Keycloak Integration Documentation

## Current State Analysis

Your app currently has:
- **AuthCheck.vue** component handling authentication state
- **LoginComponent.vue** with custom login logic
- **Reversed auth logic in App.vue** (for development purposes)
- Auth store managing authentication state

## Integration Options

### Option 1: Current Custom Implementation

#### Current Architecture
```vue
<!-- App.vue - Current structure with reversed logic -->
<AuthCheck>
  <template #unauthenticated-content>
    <!-- Shows main app (development mode) -->
    <SidebarComponent/>
    <NavbarComponent />
    <router-view />
  </template>
  
  <template #authenticated-content>
    <!-- Shows login (development mode) -->
    <LoginComponent />
  </template>
</AuthCheck>
```

#### Step 1: Fix Authentication Logic

First, correct the reversed logic in App.vue:

````vue
<template>
  <!-- App.vue - Corrected authentication flow -->
  <AuthCheck>
    <template #authenticated-content>
      <!-- Main app content for logged-in users -->
      <div class="g-sidenav-show">
        <template v-if="!isMenuOpen">
          <aside class="sidenav navbar navbar-vertical navbar-expand-xs ms-3" id="sidenav-main">
            <div class="g-sidenav-hidden">
              <div class="sidenav m-1">
                <button @click="toggleMenu" class="material-icons btn btn-outline-primary border-0 my-3 btn-sm mb-0 me-3">menu</button>
              </div>
            </div>
          </aside>
        </template>

        <template v-if="isMenuOpen">
          <aside class="sidenav navbar navbar-vertical navbar-expand-xs border-0 border-radius-xl my-3 fixed-start ms-3 bg-gradient-dark" id="sidenav-main">
            <button @click="toggleMenu" class="material-icons btn btn-outline-info btn-sm mb-0 me-3 bg-gradient-dark">close</button>
            <SidebarComponent/>
          </aside>
        </template>

        <main class="main-content position-relative max-height-vh-95 h-100 border-radius-lg">
          <NavbarComponent />
          <div class="container-fluid h-100 w-100 py-1 px-4">
            <div class="row">
              <div class="col-12">
                <router-view />
              </div>
            </div>
          </div>
        </main>
      </div>
    </template>

    <template #unauthenticated-content>
      <!-- Login form for non-authenticated users -->
      <div class="g-sidenav-hidden">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <div class="container-fluid h-100 w-100 py-1 px-4">
          <main class="main-content center position-relative max-width max-height-vh-95 h-100 border-radius-lg">
            <LoginComponent />
          </main>
        </div>
      </div>
    </template>
  </AuthCheck>
</template>
````

#### Step 2: Update Auth Store for Keycloak

Create or update your auth store to integrate with Keycloak:

````typescript
// stores/auth.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import Keycloak from 'keycloak-js'

export const useAuthStore = defineStore('auth', () => {
  // State
  const keycloak = ref<Keycloak | null>(null)
  const isAuthenticated = ref(false)
  const user = ref<any>(null)
  const token = ref<string | null>(null)
  const refreshToken = ref<string | null>(null)
  const isLoading = ref(true)
  const error = ref<string | null>(null)

  // Keycloak configuration
  const keycloakConfig = {
    url: process.env.VUE_APP_KEYCLOAK_URL || 'http://localhost:8080',
    realm: process.env.VUE_APP_KEYCLOAK_REALM || 'your-realm',
    clientId: process.env.VUE_APP_KEYCLOAK_CLIENT_ID || 'your-client-id'
  }

  // Computed
  const userRoles = computed(() => {
    if (!keycloak.value?.tokenParsed) return []
    return keycloak.value.tokenParsed.realm_access?.roles || []
  })

  const hasRole = computed(() => (role: string) => {
    return userRoles.value.includes(role)
  })

  // Actions
  async function initKeycloak() {
    try {
      isLoading.value = true
      error.value = null

      keycloak.value = new Keycloak(keycloakConfig)

      const authenticated = await keycloak.value.init({
        onLoad: 'check-sso',
        silentCheckSsoRedirectUri: window.location.origin + '/silent-check-sso.html',
        checkLoginIframe: false, // Disable for development
        pkceMethod: 'S256'
      })

      isAuthenticated.value = authenticated

      if (authenticated) {
        token.value = keycloak.value.token || null
        refreshToken.value = keycloak.value.refreshToken || null
        user.value = keycloak.value.tokenParsed
        
        // Set up token refresh
        setupTokenRefresh()
      }

      // Set up event listeners
      keycloak.value.onTokenExpired = () => {
        refreshTokens()
      }

      keycloak.value.onAuthSuccess = () => {
        isAuthenticated.value = true
        token.value = keycloak.value?.token || null
        user.value = keycloak.value?.tokenParsed || null
      }

      keycloak.value.onAuthError = () => {
        error.value = 'Authentication failed'
        logout()
      }

    } catch (err) {
      error.value = `Failed to initialize Keycloak: ${err}`
      console.error('Keycloak initialization error:', err)
    } finally {
      isLoading.value = false
    }
  }

  async function login() {
    try {
      if (!keycloak.value) {
        throw new Error('Keycloak not initialized')
      }
      
      await keycloak.value.login({
        redirectUri: window.location.origin
      })
    } catch (err) {
      error.value = `Login failed: ${err}`
      throw err
    }
  }

  async function logout() {
    try {
      if (keycloak.value) {
        await keycloak.value.logout({
          redirectUri: window.location.origin
        })
      }
      
      // Clear state
      isAuthenticated.value = false
      token.value = null
      refreshToken.value = null
      user.value = null
      
    } catch (err) {
      error.value = `Logout failed: ${err}`
      throw err
    }
  }

  async function refreshTokens() {
    try {
      if (!keycloak.value) return false

      const refreshed = await keycloak.value.updateToken(30)
      
      if (refreshed) {
        token.value = keycloak.value.token || null
        refreshToken.value = keycloak.value.refreshToken || null
        return true
      }
      
      return false
    } catch (err) {
      console.error('Token refresh failed:', err)
      await logout()
      return false
    }
  }

  function setupTokenRefresh() {
    if (!keycloak.value) return

    // Refresh token every 5 minutes
    setInterval(() => {
      refreshTokens()
    }, 5 * 60 * 1000)
  }

  // Initialize on store creation
  initKeycloak()

  return {
    // State
    keycloak: readonly(keycloak),
    isAuthenticated: readonly(isAuthenticated),
    user: readonly(user),
    token: readonly(token),
    isLoading: readonly(isLoading),
    error: readonly(error),
    
    // Computed
    userRoles,
    hasRole,
    
    // Actions
    login,
    logout,
    refreshTokens,
    initKeycloak
  }
})
````

#### Step 3: Update LoginComponent

````vue
<!-- components/LoginComponent.vue -->
<template>
  <div class="container my-5">
    <div class="row">
      <div class="col-lg-6 col-md-8 col-12 mx-auto">
        <div class="card z-index-0 fadeIn3 fadeInBottom">
          <div class="card-header p-0 position-relative mt-n4 mx-3 z-index-2">
            <div class="bg-gradient-primary shadow-primary border-radius-lg py-3 pe-1">
              <h4 class="text-white font-weight-bolder text-center mt-2 mb-0">Sign in</h4>
            </div>
          </div>
          <div class="card-body">
            <div v-if="authStore.error" class="alert alert-danger" role="alert">
              {{ authStore.error }}
            </div>
            
            <div v-if="authStore.isLoading" class="text-center">
              <div class="spinner-border" role="status">
                <span class="visually-hidden">Loading...</span>
              </div>
              <p class="mt-3">Initializing authentication...</p>
            </div>
            
            <div v-else class="text-center">
              <button 
                @click="handleLogin" 
                class="btn bg-gradient-primary w-100 my-4 mb-2"
                :disabled="authStore.isLoading">
                Sign in with Keycloak
              </button>
              
              <p class="mt-4 text-sm text-center">
                Secure authentication powered by Keycloak
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue'
import { useAuthStore } from '@/stores/auth'

export default defineComponent({
  name: 'LoginComponent',
  setup() {
    const authStore = useAuthStore()

    const handleLogin = async () => {
      try {
        await authStore.login()
      } catch (error) {
        console.error('Login error:', error)
      }
    }

    return {
      authStore,
      handleLogin
    }
  }
})
</script>
````

#### Step 4: Update Axios Instance for Token Management

````typescript
// api/axiosInstance.ts
import axios from 'axios'
import { useAuthStore } from '@/stores/auth'

const API_PREFIX = import.meta.env.VITE_API_PREFIX ?? 'api/'

export function r(path: string): string {
  return `${API_PREFIX}${path}`
}

export function a(path: string): string {
  return `/${path}`
}

const axiosInstance = axios.create({
  baseURL: '/',
  timeout: 30000,
  headers: {
    'Content-Type': 'application/json',
  },
})

// Request interceptor to add auth token
axiosInstance.interceptors.request.use(
  (config) => {
    const authStore = useAuthStore()
    
    if (authStore.token) {
      config.headers.Authorization = `Bearer ${authStore.token}`
    }
    
    return config
  },
  (error) => {
    return Promise.reject(error)
  }
)

// Response interceptor to handle token expiration
axiosInstance.interceptors.response.use(
  (response) => response,
  async (error) => {
    const authStore = useAuthStore()
    
    if (error.response?.status === 401 && authStore.isAuthenticated) {
      // Try to refresh token
      const refreshed = await authStore.refreshTokens()
      
      if (refreshed && error.config) {
        // Retry the original request with new token
        error.config.headers.Authorization = `Bearer ${authStore.token}`
        return axiosInstance.request(error.config)
      } else {
        // Refresh failed, logout user
        await authStore.logout()
      }
    }
    
    return Promise.reject(error)
  }
)

export default axiosInstance
````

### Option 2: Keycloak-Vue Plugin

#### Installation

```bash
npm install @dsb-norge/vue-keycloak-js
```

#### Configuration

````typescript
// main.ts
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import { createPinia } from 'pinia'
import { createKeycloak } from '@dsb-norge/vue-keycloak-js'

const app = createApp(App)

// Keycloak configuration
const keycloakConfig = {
  url: process.env.VUE_APP_KEYCLOAK_URL || 'http://localhost:8080',
  realm: process.env.VUE_APP_KEYCLOAK_REALM || 'your-realm',
  clientId: process.env.VUE_APP_KEYCLOAK_CLIENT_ID || 'your-client-id'
}

const keycloakOptions = {
  config: keycloakConfig,
  init: {
    onLoad: 'check-sso',
    checkLoginIframe: false,
    pkceMethod: 'S256'
  }
}

app.use(createPinia())
app.use(router)
app.use(createKeycloak, keycloakOptions)

app.mount('#app')
````

#### Usage with Plugin

````vue
<!-- components/AuthCheck.vue with plugin -->
<template>
  <div>
    <slot v-if="$keycloak.authenticated" name="authenticated-content"></slot>
    <slot v-else name="unauthenticated-content"></slot>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
  name: 'AuthCheck'
})
</script>
````

## Environment Configuration

Create a .env file for Keycloak configuration:

```env
# Keycloak Configuration
VUE_APP_KEYCLOAK_URL=http://localhost:8080
VUE_APP_KEYCLOAK_REALM=your-realm-name
VUE_APP_KEYCLOAK_CLIENT_ID=your-client-id

# API Configuration
VITE_API_PREFIX=api/
```

## Router Guards (Optional)

````typescript
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const routes = [
  // Your routes here
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

// Global navigation guard
router.beforeEach(async (to, from, next) => {
  const authStore = useAuthStore()
  
  // Wait for auth initialization
  while (authStore.isLoading) {
    await new Promise(resolve => setTimeout(resolve, 100))
  }
  
  const requiresAuth = to.matched.some(record => record.meta.requiresAuth)
  
  if (requiresAuth && !authStore.isAuthenticated) {
    await authStore.login()
  } else {
    next()
  }
})

export default router
````

## Development Vs Production

### Development Mode
- Keep reversed logic in App.vue for testing without authentication
- Use `check-sso` mode to avoid forced redirects
- Disable login iframe checks

### Production Mode
- Correct the authentication flow
- Use `login-required` mode for forced authentication
- Enable all security features
