<template>
  <div class="min-vh-100 bg-light">
    <!-- Навигационная панель -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary shadow-sm">
      <div class="container">
        <span class="navbar-brand fs-3 fw-bold">
          📚 Моя коллекция книг
        </span>
        <span class="navbar-text text-white">
          Всего книг: {{ books.length }}
        </span>
      </div>
    </nav>

    <div class="container py-4">
      <!-- Форма добавления книги -->
      <BookForm @add-book="addBook" />

      <!-- Сортировка -->
      <BookSort v-model:sort-option="sortOption" />

      <!-- Список книг -->
      <div v-if="sortedBooks.length === 0" class="text-center py-5">
        <div class="display-1 text-muted mb-3">📭</div>
        <h3 class="text-muted">Коллекция пуста</h3>
        <p class="text-muted">Добавьте первую книгу с помощью формы выше</p>
      </div>

      <div v-else class="row g-4">
        <div
          v-for="book in sortedBooks"
          :key="book.id"
          class="col-12 col-md-6 col-lg-4"
        >
          <BookCard :book="book" @delete="deleteBook(book.id)" />
        </div>
      </div>
    </div>

    <!-- Футер -->
    <footer class="bg-dark text-white text-center py-3 mt-auto">
      <div class="container">
        <p class="mb-0">© {{ currentYear }} Моя коллекция книг</p>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import BookForm from './components/BookForm.vue'
import BookCard from './components/BookCard.vue'
import BookSort from './components/BookSort.vue'

const currentYear = new Date().getFullYear()

// Состояние книг
const books = ref([])
const savedBooks = localStorage.getItem('book-collection')
if (savedBooks) {
  try {
    books.value = JSON.parse(savedBooks)
  } catch {
    books.value = []
  }
}

// Состояние сортировки
const sortOption = ref('date-desc')

// Сохранение в localStorage
watch(books, (newBooks) => {
  localStorage.setItem('book-collection', JSON.stringify(newBooks))
}, { deep: true })

// Добавление книги
const addBook = (bookData) => {
  books.value.push({
    id: Date.now(),
    ...bookData,
    dateAdded: new Date().toISOString()
  })
}

// Удаление книги
const deleteBook = (id) => {
  books.value = books.value.filter(book => book.id !== id)
}

// Сортировка книг
const sortedBooks = computed(() => {
  const arr = [...books.value]
  switch (sortOption.value) {
    case 'date-desc':
      return arr.sort((a, b) => new Date(b.dateAdded) - new Date(a.dateAdded))
    case 'date-asc':
      return arr.sort((a, b) => new Date(a.dateAdded) - new Date(b.dateAdded))
    case 'title-asc':
      return arr.sort((a, b) => a.title.localeCompare(b.title, 'ru'))
    case 'title-desc':
      return arr.sort((a, b) => b.title.localeCompare(a.title, 'ru'))
    default:
      return arr
  }
})
</script>