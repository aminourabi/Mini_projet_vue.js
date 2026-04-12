<script setup lang="ts">
import { useRouter } from 'vue-router'

const router = useRouter()
const props = defineProps(['book'])
</script>

<template>
  <div class="card">

    <!-- Image -->
    <div class="image-container" @click="router.push(`/books/${props.book.id}`)">
      <img :src="props.book.image" alt="cover" />
    </div>

    <!-- Content -->
    <div class="content">

      <!-- Title -->
      <h2 class="title">
        {{ props.book.title }}
      </h2>


      <!-- Author -->
      <p class="author">
        {{ props.book.author?.prenom }} {{ props.book.author?.nom }}
      </p>
      <!-- Button -->
      <button
        class="btn"
        @click="router.push(`/books/${props.book.id}`)"
      >
        View Details
      </button>

    </div>

  </div>
</template>

<style scoped>
.card {
  width: 260px;
  background-color: #ffffff;
  border-radius: 4px;
  border: 1px solid #ddd;
  overflow: hidden;
  font-family: Arial, sans-serif;
}

.image-container {
  width: 100%;
  height: 180px;
  overflow: hidden;
  cursor: pointer;
}

.image-container img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.content {
  padding: 12px;
}

.title {
  font-size: 14px;
  font-weight: 600;
  color: #222;
  margin-bottom: 6px;
}


.author {
  font-size: 12px;
  color: #666;
  margin-bottom: 8px;
}

.badge {
  display: inline-block;
  background-color: #2ecc71;
  color: white;
  font-size: 12px;
  padding: 4px 10px;
  border-radius: 20px;
  margin-bottom: 10px;
}

.btn {
  width: 100%;
  padding: 8px;
  background-color: #2b6cb0;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

.btn:hover {
  background-color: #1e4e8c;
}
</style>