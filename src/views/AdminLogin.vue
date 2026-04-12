<script setup lang="ts">
import { reactive, ref } from 'vue'
import axios from 'axios'
import { useRouter } from 'vue-router'

const router = useRouter()

const loading = ref(false)
const message = ref('')
const isError = ref(false)

const form = reactive({ identifiant: '', password: '' })

const handleLogin = async () => {
  loading.value = true
  message.value = ''
  isError.value = false

  try {
    const res = await axios.post('http://localhost:3000/auth/signin', form)

    if (res.data.role !== 'admin') {
      message.value = 'Access denied: Administrators only'
      isError.value = true
      return
    }

    localStorage.setItem('token', res.data.access_token)
    localStorage.setItem('username', res.data.username)
    localStorage.setItem('role', res.data.role)
    localStorage.setItem('userId', res.data.id)

    router.push('/admin/books')
  } catch (err: any) {
    message.value = err.response?.data?.message || 'Admin login failed'
    isError.value = true
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div class="page">

    <div class="card">

      <!-- Header -->
      <div class="header">
        <h1>Admin login</h1>
      </div>

      <!-- Form -->
      <form @submit.prevent="handleLogin" class="form">

        <!-- Username -->
        <div class="field">
          <label>Username</label>
          <input
            v-model="form.identifiant"
            type="text"
            placeholder="admin123"
          />
        </div>

        <!-- Password -->
        <div class="field">
          <label>Password</label>
          <input
            v-model="form.password"
            type="password"
            placeholder="••••••••"
          />
        </div>

        <!-- Button -->
        <button type="submit" :disabled="loading" class="btn">
          {{ loading ? 'Authenticating...' : 'Sign In' }}
        </button>

        <!-- Message -->
        <p v-if="message" :class="['message', isError ? 'error' : 'success']">
          {{ message }}
        </p>

        <!-- Footer -->
        <div class="footer">
          <router-link to="/login">
            Return to User
          </router-link>
        </div>

      </form>
    </div>

  </div>
</template>

<style scoped>
/* Page */
.page {
  min-height: 100vh;
  background-color: #f3f4f6;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
}

/* Card */
.card {
  width: 100%;
  max-width: 400px;
  background-color: white;
  padding: 2rem;
  border-radius: 16px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.08);
  border: 1px solid #e5e7eb;
}

/* Header */
.header {
  text-align: center;
  margin-bottom: 2rem;
}

.header h1 {
  font-size: 22px;
  font-weight: bold;
  color: #111827;
}

.header p {
  font-size: 14px;
  color: #6b7280;
  margin-top: 4px;
}

/* Form */
.form {
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
}

/* Field */
.field {
  display: flex;
  flex-direction: column;
}

.field label {
  font-size: 13px;
  margin-bottom: 4px;
  color: #374151;
}

.field input {
  padding: 10px 14px;
  border: 1px solid #d1d5db;
  font-size: 14px;
  transition: 0.2s;
}

.field input:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 2px rgba(37, 99, 235, 0.2);
}

/* Button */
.btn {
  margin-top: 5px;
  padding: 10px;
  border: none;
  background-color: #2563eb;
  color: white;
  font-weight: 600;
  cursor: pointer;
  transition: 0.25s;
}

.btn:hover {
  background-color: #1d4ed8;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* Message */
.message {
  text-align: center;
  font-size: 13px;
  padding: 10px;
  border-radius: 8px;
}

.error {
  background-color: #fef2f2;
  color: #dc2626;
  border: 1px solid #fecaca;
}

.success {
  background-color: #f0fdf4;
  color: #16a34a;
  border: 1px solid #bbf7d0;
}

/* Footer */
.footer {
  text-align: right;
  padding-top: 1rem;
}

.footer a {
  font-size: 13px;
  color: #6b7280;
  text-decoration: none;
  transition: 0.2s;
}

.footer a:hover {
  color: #111827;
}
</style>