<template>
  <div class="auth-container">
    <h2>{{ isLogin ? 'Login' : 'Registration' }}</h2>

    <form @submit.prevent="handleSubmit">
      <input 
        v-if="!isLogin"
        v-model="name" 
        placeholder="Full Name" 
        required 
      />
      <input 
        v-model="email" 
        type="email" 
        required 
        placeholder="Email" 
      />
      <input 
        v-model="password" 
        type="password" 
        required 
        placeholder="Password"
        minlength="6"
      />
      
      <p v-if="errorMessage" class="error">{{ errorMessage }}</p>
      
      <button type="submit">{{ isLogin ? 'Login' : 'Register' }}</button>
    </form>

    <p class="toggle-auth">
      {{ isLogin ? "Don't have an account?" : "Already have an account?" }}
      <a href="#" @click.prevent="toggleMode">
        {{ isLogin ? 'Register' : 'Login' }}
      </a>
    </p>
  </div>
</template>

<script setup>
/* eslint-disable no-undef */
import { ref } from 'vue'

const emit = defineEmits(['authenticated'])

const isLogin = ref(true)
const name = ref('')
const email = ref('')
const password = ref('')
const errorMessage = ref('')

const toggleMode = () => {
  isLogin.value = !isLogin.value
  errorMessage.value = ''
  name.value = ''
  email.value = ''
  password.value = ''
}

const handleSubmit = () => {
  errorMessage.value = ''

  if (isLogin.value) {
    // LOGIN
    const users = JSON.parse(localStorage.getItem('users') || '[]')
    const user = users.find(u => u.email === email.value && u.password === password.value)
    
    if (user) {
      localStorage.setItem('currentUser', JSON.stringify(user))
      emit('authenticated', user)
    } else {
      errorMessage.value = 'Invalid email or password'
    }
  } else {
    // REGISTRATION
    const users = JSON.parse(localStorage.getItem('users') || '[]')
    
    // Check if email already exists
    if (users.some(u => u.email === email.value)) {
      errorMessage.value = 'Email already registered'
      return
    }
    
    const newUser = {
      id: Date.now(),
      name: name.value,
      email: email.value,
      password: password.value
    }
    
    users.push(newUser)
    localStorage.setItem('users', JSON.stringify(users))
    localStorage.setItem('currentUser', JSON.stringify(newUser))
    
    emit('authenticated', newUser)
  }
}
</script>

<style scoped>
.auth-container {
  max-width: 480px;
  width: 100%;
  margin: 0 auto;
  padding: 50px 45px;
  background: white;
  border-radius: 16px;
  box-shadow: 
    0 20px 60px rgba(0, 0, 0, 0.15),
    0 0 0 1px rgba(0, 0, 0, 0.05);
}

.auth-container h2 {
  font-family: 'Playfair Display', serif;
  color: #1a1a2e;
  font-size: 36px;
  font-weight: 700;
  margin-bottom: 35px;
  text-align: center;
  letter-spacing: -0.5px;
}

input, button {
  width: 100%;
  padding: 16px 18px;
  margin-bottom: 16px;
  border: 2px solid #e2e8f0;
  border-radius: 10px;
  box-sizing: border-box;
  font-size: 15px;
  transition: all 0.2s ease;
  font-family: 'Inter', sans-serif;
}

input {
  background: #f8fafc;
  color: #1e293b;
  font-weight: 400;
}

input:focus {
  outline: none;
  border-color: #f4c430;
  background: white;
  box-shadow: 0 0 0 3px rgba(244, 196, 48, 0.1);
}

input::placeholder {
  color: #94a3b8;
  font-weight: 400;
}

button {
  background: linear-gradient(135deg, #f4c430 0%, #d4a320 100%);
  color: white;
  border: none;
  cursor: pointer;
  font-size: 16px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  box-shadow: 0 4px 12px rgba(244, 196, 48, 0.3);
  margin-top: 8px;
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(244, 196, 48, 0.4);
}

button:active {
  transform: translateY(0);
}

.error {
  color: #ef4444;
  font-size: 14px;
  margin-bottom: 16px;
  padding: 12px 16px;
  background: #fef2f2;
  border-left: 3px solid #ef4444;
  border-radius: 8px;
  font-weight: 500;
}

.toggle-auth {
  text-align: center;
  margin-top: 28px;
  color: #64748b;
  font-size: 14px;
  font-weight: 400;
}

.toggle-auth a {
  color: #f4c430;
  text-decoration: none;
  font-weight: 600;
  transition: all 0.2s ease;
  border-bottom: 1px solid transparent;
  margin-left: 4px;
}

.toggle-auth a:hover {
  color: #d4a320;
  border-bottom: 1px solid #d4a320;
}
</style>