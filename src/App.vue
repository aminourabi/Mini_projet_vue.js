<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import AdminNavbar from './components/AdminNavbar.vue'
import Navbar from './components/Navbar.vue'
// import Footer from './components/Footer.vue'

const route = useRoute()

// Admin routes
const isAdminRoute = computed(() => {
  return route?.path?.startsWith('/admin') && route?.path !== '/admin/login'
})

// Hide navbar/footer
const isAuthRoute = computed(() => {
  return route?.path === '/admin/login' || route?.path?.startsWith('/admin')
})
</script>

<template>
  <!-- ADMIN LAYOUT -->
  <div v-if="isAdminRoute" class="admin-layout">
    <AdminNavbar />

    <main class="admin-content">
      <router-view />
    </main>
  </div>

  <!-- USER LAYOUT -->
  <div v-else class="user-layout">
    <Navbar v-if="!isAuthRoute" />
    
    <main class="main">
      <router-view />
    </main>

    <!-- <Footer /> -->
  </div>
</template>

<style scoped>
/* ===== ADMIN LAYOUT (FIXED) ===== */
.admin-layout {
  display: flex;
  flex-direction: column; /* 🔥 THIS IS THE FIX */
  min-height: 100vh;
  background-color: #f3f4f6;
  font-family: sans-serif;
}

/* Content under navbar */
.admin-content {
  flex: 1;
  padding: 2rem;
  overflow-y: auto;
}

/* ===== USER LAYOUT ===== */
.user-layout {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  font-family: sans-serif;
}

.main {
  flex: 1;
}
</style>