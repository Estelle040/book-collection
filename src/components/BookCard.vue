<template>
  <div class="card h-100 shadow-sm hover-shadow">
    <!-- Обложка -->
    <div class="card-img-wrapper bg-light d-flex align-items-center justify-content-center">
      <img
        v-if="book.coverUrl"
        :src="book.coverUrl"
        :alt="book.title"
        class="card-img-top book-cover"
        @error="handleImageError"
      />
      <div v-else class="text-center text-muted p-4">
        <div class="display-3 mb-2">📖</div>
        <span>Нет обложки</span>
      </div>
    </div>

    <div class="card-body d-flex flex-column">
      <!-- Жанр -->
      <span class="badge bg-primary mb-2 align-self-start">{{ book.genre }}</span>

      <!-- Название -->
      <h5 class="card-title fw-bold">{{ book.title }}</h5>

      <!-- Автор -->
      <p class="card-text text-muted mb-2">
        <i class="bi bi-person"></i> {{ book.author }}
      </p>

      <!-- Описание -->
      <p v-if="book.description" class="card-text flex-grow-1 small">
        {{ book.description }}
      </p>

      <!-- Дата добавления -->
      <p class="card-text mt-auto">
        <small class="text-muted">
          <i class="bi bi-calendar"></i>
          Добавлено: {{ formattedDate }}
        </small>
      </p>

      <!-- Кнопка удаления -->
      <button
        @click="$emit('delete')"
        class="btn btn-outline-danger btn-sm w-100 mt-2"
      >
        <i class="bi bi-trash"></i> Удалить
      </button>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  book: {
    type: Object,
    required: true
  }
})

defineEmits(['delete'])

const formattedDate = computed(() => {
  if (!props.book.dateAdded) return ''
  return new Date(props.book.dateAdded).toLocaleDateString('ru-RU', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
})

const handleImageError = (event) => {
  event.target.style.display = 'none'
  event.target.parentElement.innerHTML = `
    <div class="text-center text-muted p-4">
      <div class="display-3 mb-2">📖</div>
      <span>Не удалось загрузить обложку</span>
    </div>
  `
}
</script>

<style scoped>
.card-img-wrapper {
  height: 250px;
  overflow: hidden;
  border-radius: 0.375rem 0.375rem 0 0;
}

.book-cover {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.hover-shadow {
  transition: box-shadow 0.3s ease, transform 0.3s ease;
}

.hover-shadow:hover {
  box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.15) !important;
  transform: translateY(-2px);
}
</style>