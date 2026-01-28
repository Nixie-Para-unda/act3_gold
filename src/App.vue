<template>
  <div id="app">
    <header>
      <h1>⚱️ Gold Price Calculator</h1>
      <p class="subtitle">Real-time gold prices in PHP</p>
    </header>

    <main>
      <RegistrationForm 
        v-if="!isAuthenticated" 
        @authenticated="handleAuthentication"
      />
      
      <GoldCalculator 
        v-else 
        @logout="handleLogout"
      />
    </main>

    <footer>
      <p>Prices sourced from <a href="https://goldpricez.com/ph/gram" target="_blank">GoldPriceZ.com</a></p>
      <p class="disclaimer">Disclaimer: Prices are for reference only. Actual prices may vary.</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import RegistrationForm from './RegistrationForm.vue'
import GoldCalculator from './GoldCalculator.vue'

const isAuthenticated = ref(false)

// Check if user is already logged in
onMounted(() => {
  const currentUser = localStorage.getItem('currentUser')
  if (currentUser) {
    isAuthenticated.value = true
  }
})

// Handle successful authentication
const handleAuthentication = () => {
  isAuthenticated.value = true
}

// Handle logout
const handleLogout = () => {
  isAuthenticated.value = false
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:wght@600;700&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: #f8f9fa;
  min-height: 100vh;
  position: relative;
  color: #2c3e50;
}

body::before {
  content: '';
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: 
    linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  z-index: 0;
}

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  position: relative;
  z-index: 1;
}

header {
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.98) 0%, rgba(255, 255, 255, 0.95) 100%);
  padding: 60px 20px;
  text-align: center;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  border-bottom: 3px solid #f4c430;
  backdrop-filter: blur(10px);
}

header h1 {
  font-family: 'Playfair Display', serif;
  color: #1a1a2e;
  font-size: 52px;
  font-weight: 700;
  margin-bottom: 12px;
  letter-spacing: -1px;
  line-height: 1.2;
}

.subtitle {
  color: #64748b;
  font-size: 16px;
  font-weight: 500;
  letter-spacing: 1.5px;
  text-transform: uppercase;
}

main {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
}

footer {
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.98) 0%, rgba(255, 255, 255, 0.95) 100%);
  color: #475569;
  text-align: center;
  padding: 35px 20px;
  border-top: 1px solid rgba(0, 0, 0, 0.05);
  box-shadow: 0 -4px 20px rgba(0, 0, 0, 0.05);
  backdrop-filter: blur(10px);
}

footer p {
  font-size: 14px;
  line-height: 1.8;
}

footer a {
  color: #f4c430;
  text-decoration: none;
  font-weight: 600;
  transition: all 0.3s ease;
  border-bottom: 1px solid transparent;
}

footer a:hover {
  color: #d4a320;
  border-bottom: 1px solid #d4a320;
}

.disclaimer {
  font-size: 12px;
  margin-top: 12px;
  color: #94a3b8;
  font-weight: 400;
}
</style>