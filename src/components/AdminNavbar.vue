<script setup lang="ts">
import { useRouter, useRoute } from 'vue-router'

const router = useRouter()
const route = useRoute()

const logout = () => {
  localStorage.clear()
  router.push('/admin/login')
}

const isActive = (path: string) => route.path.startsWith(path)
</script>

<template>
  <nav class="navbar">

    <!-- Logo -->
    <div class="logo" @click="router.push('/admin/books')">
      Admin Portal
    </div>

    <!-- Links -->
    <div class="links">

      <span
        class="link"
        :class="{ active: isActive('/admin/books') }"
        @click="router.push('/admin/books')"
      >
        Manage Books
      </span>

      <span
        class="link"
        :class="{ active: isActive('/admin/authors') }"
        @click="router.push('/admin/authors')"
      >
        Manage Authors
      </span>

      <span class="link logout" @click="logout">
        Logout
      </span>

    </div>

  </nav>
</template>

<style scoped>
.navbar {
  height: 70px;
  background: linear-gradient(to right, #2c3e50, #3b82f6); /* ✅ SAME AS USER */
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 40px;
  color: white;
  border-bottom: 2px solid #ddd;
}

/* Logo */
.logo {
  font-size: 22px;
  font-weight: bold;
  cursor: pointer;
}

/* Links */
.links {
  display: flex;
  gap: 25px;
}

/* Link */
.link {
  cursor: pointer;
  font-size: 14px;
  color: #e5e7eb;
  transition: 0.2s;
}

/* Hover */
.link:hover {
  color: white;
}

/* Active (same as user) */
.link.active {
  font-weight: bold;
  text-decoration: underline;
  color: white;
}

/* Logout */
.logout {
  color: #ff4d4d;
}

.logout:hover {
  color: #ff8080;
}
</style>