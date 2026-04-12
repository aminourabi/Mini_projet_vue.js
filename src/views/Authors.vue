<script setup lang="ts">
import { ref, onMounted } from 'vue'

const authors  = ref<any[]>([])
const loading  = ref(true)
const showForm = ref(false)
const form     = ref({ prenom: '', nom: '' })

onMounted(async () => {
  await fetchAuthors()
  loading.value = false
})

const fetchAuthors = async () => {
  const res = await fetch('http://localhost:3000/author/all')
  authors.value = await res.json()
}

const submitForm = async () => {
  await fetch('http://localhost:3000/author/add', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(form.value)
  })
  form.value = { prenom: '', nom: '' }
  showForm.value = false
  await fetchAuthors()
}
</script>

<template>
  <div class="page">

    <!-- Header -->
    <div class="header">
      <h1>Manage Authors</h1>
      <button @click="showForm = true" class="btn-primary">
        Add Author
      </button>
    </div>

    <p v-if="loading" class="loading">Loading...</p>

    <!-- Table -->
    <div v-else class="table-container">
      <table>
        <thead>
          <tr>
            <th>ID</th>
            <th>First Name</th>
            <th>Last Name</th>
            <th>Books</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="author in authors" :key="author.id">
            <td class="id">{{ author.id }}</td>
            <td class="name">{{ author.prenom }}</td>
            <td>{{ author.nom }}</td>
            <td class="books">
              {{ author.listeLivres?.length ?? 0 }} book(s)
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Modal -->
    <div v-if="showForm" class="modal-overlay">
      <div class="modal">

        <h2>Add Author</h2>

        <div class="inputs">
          <input v-model="form.prenom" placeholder="First Name" />
          <input v-model="form.nom" placeholder="Last Name" />
        </div>

        <div class="actions">
          <button @click="submitForm" class="btn-primary">
            Create
          </button>
          <button @click="showForm = false" class="btn-secondary">
            Cancel
          </button>
        </div>

      </div>
    </div>

  </div>
</template>

<style scoped>
/* Page */
.page {
  padding: 2rem;
  background-color: #f3f4f6;
  min-height: 100vh;
}

/* Header */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.header h1 {
  font-size: 22px;
  font-weight: bold;
  color: #1f2937;
}

/* Buttons */
.btn-primary {
  background-color: #2563eb;
  color: white;
  padding: 8px 16px;
  border-radius: 12px;
  border: none;
  cursor: pointer;
  transition: 0.25s;
}

.btn-primary:hover {
  background-color: #1d4ed8;
}

.btn-secondary {
  background-color: #e5e7eb;
  color: #374151;
  padding: 8px;
  border-radius: 12px;
  border: none;
  cursor: pointer;
  transition: 0.25s;
}

.btn-secondary:hover {
  background-color: #d1d5db;
}

/* Loading */
.loading {
  text-align: center;
  color: #6b7280;
}

/* Table */
.table-container {
  background-color: white;
  border-radius: 16px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.08);
  overflow: hidden;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}

thead {
  background-color: #f9fafb;
  color: #6b7280;
  text-transform: uppercase;
  font-size: 12px;
}

th {
  padding: 12px;
  text-align: left;
}

td {
  padding: 12px;
}

tbody tr {
  border-top: 1px solid #f3f4f6;
}

.id {
  color: #9ca3af;
}

.name {
  font-weight: 600;
  color: #1f2937;
}

.books {
  color: #6b7280;
}

/* Modal */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 50;
}

.modal {
  background: white;
  padding: 1.5rem;
  border-radius: 16px;
  width: 100%;
  max-width: 350px;
  box-shadow: 0 15px 35px rgba(0,0,0,0.15);
}

.modal h2 {
  margin-bottom: 1rem;
  font-size: 18px;
  font-weight: bold;
}

/* Inputs */
.inputs {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.inputs input {
  padding: 10px 14px;
  border-radius: 10px;
  border: 1px solid #d1d5db;
  font-size: 14px;
  transition: 0.2s;
}

.inputs input:focus {
  outline: none;
  border-color: #2563eb;
}

/* Actions */
.actions {
  display: flex;
  gap: 10px;
  margin-top: 1.2rem;
}
</style>