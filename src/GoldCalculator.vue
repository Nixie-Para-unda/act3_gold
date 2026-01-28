<!-- eslint-disable no-undef -->
<template>
  <div class="calculator-app">
    <!-- User Info Header -->
    <div class="app-header" v-if="currentUser">
      <div class="user-info">
        <div class="welcome-text">
          <span class="greeting">Welcome back,</span>
          <span class="user-name">{{ currentUser.name }}</span>
        </div>
        <button @click="logout" class="logout-btn">
          <span class="logout-icon">→</span>
          Logout
        </button>
      </div>
    </div>

    <!-- Loading State -->
    <div v-if="loading && !hasAnyPrices" class="status-message loading">
      <div class="spinner"></div>
      <p>Loading gold prices for all karats...</p>
    </div>

    <!-- Error State -->
    <div v-else-if="error && !hasAnyPrices" class="status-message error">
      <span class="error-icon">⚠</span>
      <p>{{ error }}</p>
      <button @click="fetchAllPrices" class="retry-btn">Retry</button>
    </div>

    <!-- Calculators Grid -->
    <div v-else class="calculators-container">
      
      <!-- Quick Navigation -->
      <div class="quick-nav">
        <div class="quick-nav-header">
          <h3 class="quick-nav-title">Quick Jump to Karat</h3>
          <button @click="fetchAllPrices" class="refresh-compact-btn" :disabled="loading">
            <span class="refresh-icon">↻</span>
            {{ loading ? 'Updating...' : 'Refresh Prices' }}
          </button>
        </div>
        <div class="quick-nav-buttons">
          <button 
            v-for="karat in popularKarats" 
            :key="`nav-${karat}`"
            @click="scrollToCalculator(karat)"
            class="quick-nav-btn"
          >
            {{ karat }}K
          </button>
          <button 
            @click="showAllNav = !showAllNav"
            class="quick-nav-btn more-btn"
          >
            {{ showAllNav ? 'Less ▲' : 'All ▼' }}
          </button>
        </div>
        
        <!-- All Karats Navigation -->
        <transition name="expand">
          <div v-if="showAllNav" class="all-nav-grid">
            <button 
              v-for="karat in allKarats" 
              :key="`nav-all-${karat}`"
              @click="scrollToCalculator(karat)"
              class="all-nav-btn"
            >
              {{ karat }}K
            </button>
          </div>
        </transition>
      </div>

      <!-- Individual Calculators -->
      <div class="calculators-grid">
        <div 
          v-for="karat in allKarats" 
          :key="`calc-${karat}`"
          :ref="el => setCalculatorRef(karat, el)"
          :class="['calculator-card', { popular: isPopularKarat(karat) }]"
        >
          <!-- Calculator Header -->
          <div class="calculator-header">
            <div class="karat-badge">
              <span class="karat-value">{{ karat }}K</span>
              <span class="purity-value">{{ getPurityPercentage(karat) }}%</span>
            </div>
            <div class="price-display">
              <span class="price-label">Price per gram</span>
              <div class="price-value">
                <span class="currency">₱</span>
                <span class="amount">{{ formatPrice(goldPrices[karat.toString()] || 0) }}</span>
              </div>
            </div>
            <div v-if="isPopularKarat(karat)" class="popular-badge">
              Popular
            </div>
          </div>

          <!-- Calculator Body -->
          <div class="calculator-body">
            <!-- Weight Input -->
            <div class="input-group">
              <label :for="`weight-${karat}`">Weight</label>
              <div class="input-row">
                <input 
                  :id="`weight-${karat}`"
                  type="number" 
                  v-model.number="calculators[karat].weight" 
                  min="0" 
                  step="0.01"
                  placeholder="0.00"
                  @input="calculateTotal(karat)"
                />
                <select 
                  v-model="calculators[karat].unit"
                  @change="calculateTotal(karat)"
                  class="unit-select"
                >
                  <option value="grams">g</option>
                  <option value="kilograms">kg</option>
                </select>
              </div>
            </div>

            <!-- Making Charge -->
            <div class="input-group">
              <label :for="`making-${karat}`">
                Making Charge
                <span class="label-hint">(craftsmanship)</span>
              </label>
              <div class="input-wrapper">
                <span class="input-prefix">₱</span>
                <input 
                  :id="`making-${karat}`"
                  type="number" 
                  v-model.number="calculators[karat].makingCharge" 
                  min="0"
                  @input="calculateTotal(karat)"
                  class="with-prefix"
                />
              </div>
            </div>

            <!-- Cost Breakdown -->
            <div class="breakdown">
              <div class="breakdown-row">
                <span class="breakdown-label">Gold Cost</span>
                <span class="breakdown-value">₱{{ formatPrice(calculators[karat].goldCost) }}</span>
              </div>
              <div class="breakdown-row">
                <span class="breakdown-label">Making Charge</span>
                <span class="breakdown-value">₱{{ formatPrice(calculators[karat].makingCharge) }}</span>
              </div>
              <div class="breakdown-row">
                <span class="breakdown-label">Subtotal</span>
                <span class="breakdown-value">₱{{ formatPrice(calculators[karat].subtotal) }}</span>
              </div>
              <div class="breakdown-row subtle">
                <span class="breakdown-label">Tax (12%)</span>
                <span class="breakdown-value">₱{{ formatPrice(calculators[karat].tax) }}</span>
              </div>
            </div>

            <!-- Total -->
            <div class="total-section">
              <span class="total-label">Total Amount</span>
              <span class="total-value">₱{{ formatPrice(calculators[karat].total) }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Back to Top Button -->
    <transition name="fade">
      <button 
        v-if="showBackToTop" 
        @click="scrollToTop"
        class="back-to-top"
      >
        ↑
      </button>
    </transition>

    <!-- Footer -->
    <div class="app-footer">
      <p class="footer-note">Price data from goldpricez.com • Calculations include 12% tax</p>
    </div>
  </div>
</template>

<script setup>
/* eslint-disable no-undef */
import { ref, reactive, onMounted, onUnmounted, computed } from 'vue'

const emit = defineEmits(['logout'])

// ==========================================
// CONSTANTS
// ==========================================
const TAX_RATE = 0.12
const MAKING_CHARGE_DEFAULT = 1200
const CACHE_DURATION = 5 * 60 * 1000 // 5 minutes

// ==========================================
// STATE
// ==========================================
const currentUser = ref(null)
const goldPrices = ref({})
const loading = ref(true)
const error = ref(null)
const lastUpdated = ref('')
const showAllNav = ref(false)
const showBackToTop = ref(false)

// Calculator refs for scrolling
const calculatorRefs = reactive({})

// ==========================================
// KARAT CONFIGURATION
// ==========================================
const popularKarats = [24, 22, 18, 14, 10]
const allKarats = Array.from({ length: 24 }, (_, i) => i + 1)

// Initialize calculator state for each karat
const calculators = reactive({})

// Initialize all calculators
allKarats.forEach(karat => {
  calculators[karat] = {
    weight: 1,
    unit: 'grams',
    makingCharge: MAKING_CHARGE_DEFAULT,
    goldCost: 0,
    subtotal: 0,
    tax: 0,
    total: 0
  }
})

// ==========================================
// COMPUTED
// ==========================================
const hasAnyPrices = computed(() => {
  return Object.keys(goldPrices.value).length > 0
})

// ==========================================
// LIFECYCLE
// ==========================================
onMounted(() => {
  loadCurrentUser()
  fetchAllPrices()
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})

// ==========================================
// USER MANAGEMENT
// ==========================================
const loadCurrentUser = () => {
  const user = localStorage.getItem('currentUser')
  if (user) {
    currentUser.value = JSON.parse(user)
  }
}

const logout = () => {
  localStorage.removeItem('currentUser')
  currentUser.value = null
  emit('logout')
}

// ==========================================
// PRICE FETCHING
// ==========================================
const fetchAllPrices = async () => {
  loading.value = true
  error.value = null
  
  try {
    // Check cache first
    const cachedData = getCachedPrices()
    if (cachedData) {
      goldPrices.value = cachedData.prices
      lastUpdated.value = cachedData.timestamp
      loading.value = false
      calculateAllTotals()
      return
    }

    // Fetch prices for all karats
    // In production, you would fetch from goldpricez.com/ph/{karat}k/gram
    const prices = {}
    const basePrice24K = 9939.45 // PHP per gram for 24K gold
    
    for (let karat = 1; karat <= 24; karat++) {
      const purityMultiplier = karat / 24
      prices[karat.toString()] = parseFloat((basePrice24K * purityMultiplier).toFixed(2))
    }
    
    goldPrices.value = prices
    
    // Cache the results
    cachePrices(prices)
    
    lastUpdated.value = formatDateTime(new Date())
    loading.value = false
    
    // Calculate all totals after prices are loaded
    calculateAllTotals()
    
  } catch (err) {
    console.error('Error fetching gold prices:', err)
    error.value = 'Unable to fetch current prices. Please try again.'
    loading.value = false
  }
}

// ==========================================
// CACHING
// ==========================================
const getCachedPrices = () => {
  try {
    const cachedPrices = localStorage.getItem('goldPrices')
    const cachedTimestamp = localStorage.getItem('goldPricesTimestamp')
    
    if (cachedPrices && cachedTimestamp) {
      const cacheAge = Date.now() - parseInt(cachedTimestamp)
      
      if (cacheAge < CACHE_DURATION) {
        return {
          prices: JSON.parse(cachedPrices),
          timestamp: formatDateTime(new Date(parseInt(cachedTimestamp)))
        }
      }
    }
  } catch (err) {
    console.error('Error reading cache:', err)
  }
  
  return null
}

const cachePrices = (prices) => {
  try {
    localStorage.setItem('goldPrices', JSON.stringify(prices))
    localStorage.setItem('goldPricesTimestamp', Date.now().toString())
  } catch (err) {
    console.error('Error caching prices:', err)
  }
}

// ==========================================
// CALCULATIONS
// ==========================================
const calculateTotal = (karat) => {
  const calc = calculators[karat]
  const pricePerGram = goldPrices.value[karat.toString()] || 0
  
  // Convert weight to grams
  const weightInGrams = calc.unit === 'kilograms' ? calc.weight * 1000 : calc.weight
  
  // Calculate costs
  calc.goldCost = weightInGrams * pricePerGram
  calc.subtotal = calc.goldCost + calc.makingCharge
  calc.tax = calc.subtotal * TAX_RATE
  calc.total = calc.subtotal + calc.tax
}

const calculateAllTotals = () => {
  allKarats.forEach(karat => {
    calculateTotal(karat)
  })
}

// ==========================================
// NAVIGATION
// ==========================================
const setCalculatorRef = (karat, el) => {
  if (el) {
    calculatorRefs[karat] = el
  }
}

const scrollToCalculator = (karat) => {
  const element = calculatorRefs[karat]
  if (element) {
    const offset = 100 // Space from top
    const elementPosition = element.getBoundingClientRect().top + window.pageYOffset
    const offsetPosition = elementPosition - offset
    
    window.scrollTo({
      top: offsetPosition,
      behavior: 'smooth'
    })
    
    // Highlight the calculator briefly
    element.classList.add('highlight')
    setTimeout(() => {
      element.classList.remove('highlight')
    }, 2000)
  }
  
  showAllNav.value = false
}

const scrollToTop = () => {
  window.scrollTo({
    top: 0,
    behavior: 'smooth'
  })
}

const handleScroll = () => {
  showBackToTop.value = window.pageYOffset > 500
}

// ==========================================
// HELPERS
// ==========================================
const isPopularKarat = (karat) => {
  return popularKarats.includes(karat)
}

const getPurityPercentage = (karat) => {
  return ((karat / 24) * 100).toFixed(2)
}

const formatPrice = (value) => {
  return value.toLocaleString('en-US', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  })
}

const formatDateTime = (date) => {
  return date.toLocaleString('en-US', {
    month: 'short',
    day: 'numeric',
    year: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  })
}
</script>

<style scoped>
* {
  box-sizing: border-box;
}

/* ==========================================
   APP LAYOUT
   ========================================== */
.calculator-app {
  min-height: 100vh;
  padding: 24px 32px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', system-ui, sans-serif;
  background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
}

/* ==========================================
   HEADER
   ========================================== */
.app-header {
  margin-bottom: 20px;
}

.user-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 24px;
  background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  margin-bottom: 20px;
}

.welcome-text {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.greeting {
  font-size: 11px;
  color: #64748b;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.user-name {
  font-size: 16px;
  color: #0f172a;
  font-weight: 700;
}

.logout-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 10px 20px;
  background: #ef4444;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.logout-btn:hover {
  background: #dc2626;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(239, 68, 68, 0.25);
}

.logout-icon {
  font-size: 18px;
  font-weight: bold;
}

/* ==========================================
   STATUS MESSAGES
   ========================================== */
.status-message {
  margin: 0 auto 30px;
  max-width: 800px;
  text-align: center;
  padding: 40px 20px;
  border-radius: 12px;
}

.status-message.loading {
  background: linear-gradient(135deg, #fef9e7 0%, #fcf4dd 100%);
  border: 2px solid #f4e4c1;
  color: #92400e;
}

.status-message.error {
  background: linear-gradient(135deg, #fef2f2 0%, #fee2e2 100%);
  border: 2px solid #fecaca;
  color: #991b1b;
}

.spinner {
  width: 40px;
  height: 40px;
  margin: 0 auto 16px;
  border: 3px solid #f4e4c1;
  border-top-color: #d97706;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.error-icon {
  display: block;
  font-size: 32px;
  margin-bottom: 12px;
}

.retry-btn {
  margin-top: 16px;
  padding: 12px 28px;
  background: #dc2626;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.retry-btn:hover {
  background: #b91c1c;
}

/* ==========================================
   QUICK NAVIGATION
   ========================================== */
.quick-nav {
  margin-bottom: 24px;
  padding: 20px 24px;
  background: white;
  border-radius: 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  border: 2px solid #e2e8f0;
}

.quick-nav-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  flex-wrap: wrap;
  gap: 12px;
}

.quick-nav-title {
  font-size: 14px;
  font-weight: 700;
  color: #334155;
  margin: 0;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.refresh-compact-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 8px 16px;
  background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 13px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.2s ease;
  text-transform: uppercase;
  letter-spacing: 0.3px;
  box-shadow: 0 2px 8px rgba(59, 130, 246, 0.3);
}

.refresh-compact-btn:hover:not(:disabled) {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.4);
}

.refresh-compact-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.refresh-compact-btn .refresh-icon {
  font-size: 16px;
  font-weight: bold;
}

.quick-nav-buttons {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.quick-nav-btn {
  padding: 10px 20px;
  background: #f8fafc;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  color: #334155;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.2s ease;
}

.quick-nav-btn:hover {
  background: #fef9e7;
  border-color: #d97706;
  color: #d97706;
  transform: translateY(-2px);
}

.quick-nav-btn.more-btn {
  background: white;
  border-style: dashed;
  min-width: 80px;
}

.expand-enter-active,
.expand-leave-active {
  transition: all 0.3s ease;
  overflow: hidden;
}

.expand-enter-from,
.expand-leave-to {
  opacity: 0;
  max-height: 0;
}

.expand-enter-to,
.expand-leave-from {
  opacity: 1;
  max-height: 300px;
}

.all-nav-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(60px, 1fr));
  gap: 8px;
  margin-top: 12px;
  padding-top: 12px;
  border-top: 1px solid #e2e8f0;
}

.all-nav-btn {
  padding: 10px;
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  color: #334155;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.all-nav-btn:hover {
  background: #fef9e7;
  border-color: #d97706;
  color: #d97706;
  transform: scale(1.05);
}

/* ==========================================
   CALCULATORS GRID
   ========================================== */
.calculators-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
  margin-bottom: 40px;
}

.calculator-card {
  background: white;
  border-radius: 16px;
  box-shadow: 
    0 2px 4px rgba(0, 0, 0, 0.04),
    0 8px 16px rgba(0, 0, 0, 0.06);
  border: 2px solid #e2e8f0;
  transition: all 0.3s ease;
  overflow: hidden;
}

.calculator-card:hover {
  box-shadow: 
    0 4px 8px rgba(0, 0, 0, 0.06),
    0 12px 24px rgba(0, 0, 0, 0.1);
  transform: translateY(-4px);
}

.calculator-card.popular {
  border-color: #d97706;
  box-shadow: 
    0 2px 4px rgba(217, 119, 6, 0.1),
    0 8px 16px rgba(217, 119, 6, 0.15);
}

.calculator-card.highlight {
  animation: highlight-pulse 2s ease;
}

@keyframes highlight-pulse {
  0%, 100% {
    box-shadow: 
      0 2px 4px rgba(0, 0, 0, 0.04),
      0 8px 16px rgba(0, 0, 0, 0.06);
  }
  50% {
    box-shadow: 
      0 0 0 4px rgba(59, 130, 246, 0.3),
      0 8px 24px rgba(59, 130, 246, 0.4);
  }
}

/* ==========================================
   CALCULATOR HEADER
   ========================================== */
.calculator-header {
  position: relative;
  padding: 24px;
  background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
}

.popular-badge {
  position: absolute;
  top: 12px;
  right: 12px;
  padding: 6px 12px;
  background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
  color: white;
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  border-radius: 20px;
  box-shadow: 0 2px 8px rgba(245, 158, 11, 0.3);
}

.karat-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  background: rgba(245, 158, 11, 0.15);
  border: 1px solid rgba(245, 158, 11, 0.3);
  border-radius: 8px;
  margin-bottom: 16px;
}

.karat-value {
  font-size: 24px;
  font-weight: 800;
  color: #f59e0b;
}

.purity-value {
  font-size: 13px;
  font-weight: 600;
  color: #fbbf24;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.price-display {
  text-align: center;
}

.price-label {
  display: block;
  font-size: 11px;
  color: #94a3b8;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 8px;
  font-weight: 600;
}

.price-value {
  display: flex;
  align-items: baseline;
  justify-content: center;
  gap: 6px;
}

.currency {
  font-size: 18px;
  color: #cbd5e1;
  font-weight: 600;
}

.amount {
  font-size: 32px;
  font-weight: 800;
  color: #f59e0b;
  letter-spacing: -0.5px;
}

/* ==========================================
   CALCULATOR BODY
   ========================================== */
.calculator-body {
  padding: 24px;
}

.input-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 8px;
  font-size: 12px;
  font-weight: 700;
  color: #334155;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.label-hint {
  font-size: 11px;
  font-weight: 500;
  color: #94a3b8;
  text-transform: none;
  letter-spacing: 0;
  margin-left: 4px;
}

.input-row {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 8px;
}

input,
select {
  width: 100%;
  padding: 12px 14px;
  background: #f8fafc;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  font-size: 15px;
  font-weight: 600;
  color: #0f172a;
  transition: all 0.2s ease;
}

input:focus,
select:focus {
  outline: none;
  background: white;
  border-color: #d97706;
  box-shadow: 0 0 0 3px rgba(217, 119, 6, 0.1);
}

.unit-select {
  min-width: 80px;
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='10' viewBox='0 0 10 10'%3E%3Cpath fill='%23475569' d='M5 7L1 3h8z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 12px center;
  padding-right: 32px;
}

.input-wrapper {
  position: relative;
}

.input-prefix {
  position: absolute;
  left: 14px;
  top: 50%;
  transform: translateY(-50%);
  color: #64748b;
  font-weight: 700;
  font-size: 15px;
  pointer-events: none;
}

.with-prefix {
  padding-left: 32px;
}

/* ==========================================
   BREAKDOWN
   ========================================== */
.breakdown {
  background: #f8fafc;
  padding: 16px;
  border-radius: 10px;
  margin-bottom: 16px;
  border: 1px solid #e2e8f0;
}

.breakdown-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 0;
  font-size: 14px;
}

.breakdown-row.subtle {
  color: #64748b;
  border-top: 1px solid #e2e8f0;
  padding-top: 12px;
  margin-top: 4px;
}

.breakdown-label {
  font-weight: 500;
  color: #475569;
}

.breakdown-value {
  font-weight: 700;
  color: #0f172a;
}

/* ==========================================
   TOTAL
   ========================================== */
.total-section {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
  border-radius: 10px;
  margin-top: 16px;
}

.total-label {
  font-size: 13px;
  color: #cbd5e1;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.total-value {
  font-size: 28px;
  color: #f59e0b;
  font-weight: 800;
  letter-spacing: -0.5px;
}

/* ==========================================
   BACK TO TOP
   ========================================== */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.back-to-top {
  position: fixed;
  bottom: 30px;
  right: 30px;
  width: 50px;
  height: 50px;
  background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
  color: white;
  border: none;
  border-radius: 50%;
  font-size: 24px;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.4);
  transition: all 0.2s ease;
  z-index: 1000;
}

.back-to-top:hover {
  transform: translateY(-4px);
  box-shadow: 0 6px 20px rgba(59, 130, 246, 0.5);
}

/* ==========================================
   FOOTER
   ========================================== */
.app-footer {
  text-align: center;
  padding: 40px 20px;
  margin-top: 40px;
  border-top: 2px solid #e2e8f0;
}

.footer-note {
  font-size: 13px;
  color: #64748b;
  margin: 0;
  font-weight: 500;
}

/* ==========================================
   RESPONSIVE
   ========================================== */

/* Large desktops - 5 columns */
@media (min-width: 1600px) {
  .calculators-grid {
    grid-template-columns: repeat(5, 1fr);
  }
}

/* Standard desktops - 4 columns */
@media (min-width: 1200px) and (max-width: 1599px) {
  .calculators-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}

/* Small desktops/tablets - 3 columns */
@media (min-width: 900px) and (max-width: 1199px) {
  .calculators-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

/* Tablets - 2 columns */
@media (min-width: 600px) and (max-width: 899px) {
  .calculators-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .calculator-app {
    padding: 20px 24px;
  }
}

/* Mobile */
@media (max-width: 768px) {
  .calculator-app {
    padding: 16px;
  }

  .calculators-grid {
    grid-template-columns: 1fr;
  }

  .all-nav-grid {
    grid-template-columns: repeat(auto-fill, minmax(50px, 1fr));
  }

  .back-to-top {
    bottom: 20px;
    right: 20px;
    width: 45px;
    height: 45px;
  }
  
  .refresh-compact-btn {
    font-size: 11px;
    padding: 6px 12px;
  }
}

@media (max-width: 480px) {
  .user-info {
    flex-direction: column;
    gap: 12px;
    text-align: center;
  }

  .quick-nav-header {
    flex-direction: column;
    align-items: stretch;
  }

  .quick-nav-buttons {
    justify-content: center;
  }

  .amount {
    font-size: 28px;
  }

  .total-value {
    font-size: 24px;
  }
}
</style>