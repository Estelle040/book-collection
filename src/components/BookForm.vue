<template>
  <div class="card shadow-sm mb-4">
    <div class="card-header bg-primary text-white">
      <h5 class="mb-0">Добавить новую книгу</h5>
    </div>
    <div class="card-body">
      <form @submit.prevent="handleSubmit">
        <div class="row g-3">
          <!-- Название -->
          <div class="col-12">
            <label for="title" class="form-label fw-semibold">Название книги *</label>
            <input
              id="title"
              v-model.trim="form.title"
              type="text"
              class="form-control"
              placeholder="Введите название книги"
              required
            />
          </div>

          <!-- Автор -->
          <div class="col-md-6">
            <label for="author" class="form-label fw-semibold">Автор *</label>
            <input
              id="author"
              v-model.trim="form.author"
              type="text"
              class="form-control"
              placeholder="Введите имя автора"
              required
            />
          </div>

          <!-- Жанр -->
          <div class="col-md-6">
            <label for="genre" class="form-label fw-semibold">Жанр *</label>
            <select
              id="genre"
              v-model="form.genre"
              class="form-select"
              required
            >
              <option value="" disabled>Выберите жанр</option>
              <option value="Роман">Роман</option>
              <option value="Фантастика">Фантастика</option>
              <option value="Детектив">Детектив</option>
              <option value="Научная литература">Научная литература</option>
              <option value="Поэзия">Поэзия</option>
              <option value="Биография">Биография</option>
              <option value="Фэнтези">Фэнтези</option>
              <option value="Ужасы">Ужасы</option>
            </select>
          </div>

          <!-- Описание -->
          <div class="col-12">
            <label for="description" class="form-label fw-semibold">Описание</label>
            <textarea
              id="description"
              v-model.trim="form.description"
              class="form-control"
              rows="3"
              placeholder="Краткое описание книги"
            ></textarea>
          </div>

          <!-- URL обложки -->
          <div class="col-12">
            <label for="coverUrl" class="form-label fw-semibold">URL обложки</label>
            <input
              id="coverUrl"
              v-model.trim="form.coverUrl"
              type="url"
              class="form-control"
              placeholder="https://example.com/cover.jpg"
            />
          </div>

          <!-- Кнопка -->
          <div class="col-12">
            <button type="submit" class="btn btn-success w-100">
              <i class="bi bi-plus-lg"></i> Добавить книгу
            </button>
          </div>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

const emit = defineEmits(['add-book'])

const form = reactive({
  title: '',
  author: '',
  genre: '',
  description: '',
  coverUrl: ''
})

const handleSubmit = () => {
  emit('add-book', { ...form })
  form.title = ''
  form.author = ''
  form.genre = ''
  form.description = ''
  form.coverUrl = ''
}
</script>