<script setup lang="ts">
import { ref } from 'vue'
import BookList from '../components/BookList.vue';

const searchQuery = ref('')
</script>

<template>
  <div style="background-color: #f3f4f6; min-height: 100vh;">
    <div style="display: flex; justify-content: center; padding-top: 2rem; padding-left: 1rem; padding-right: 1rem;">
      <div style="display: flex; align-items: center; background-color: white; border: 1px solid #d1d5db; border-radius: 0.75rem; padding: 0.5rem 1rem; box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05); width: 100%; max-width: 28rem;">
        <span class="mdi mdi-magnify" style="color: #9ca3af; margin-right: 0.5rem; font-size: 1.125rem;" />
        <input
          v-model="searchQuery"
          type="text"
          placeholder="Search books..."
          style="flex: 1; outline: none; font-size: 0.875rem; color: #374151; background: transparent; border: none;"
        />
      </div>
    </div>
    <BookList :query="searchQuery" />
  </div>
</template>
