<template>
  <div class="card shadow-sm mb-4">
    <div class="card-body">
      <div class="row align-items-center">
        <div class="col-sm-4">
          <label for="sort" class="form-label fw-semibold mb-0">
            <i class="bi bi-sort-down"></i> Сортировка:
          </label>
        </div>
        <div class="col-sm-8">
          <select
            id="sort"
            :value="sortOption"
            @change="$emit('update:sort-option', $event.target.value)"
            class="form-select"
          >
            <option value="date-desc">Сначала новые</option>
            <option value="date-asc">Сначала старые</option>
            <option value="title-asc">По названию (А-Я)</option>
            <option value="title-desc">По названию (Я-А)</option>
          </select>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  sortOption: {
    type: String,
    default: 'date-desc'
  }
})

defineEmits(['update:sort-option'])
</script>