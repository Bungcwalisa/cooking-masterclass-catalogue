<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
  course: { type: Object, required: true }
})

const emit = defineEmits(['add'])

function handleAdd() {
  if (props.course.seatsAvailable <= 0) return
  emit('add', props.course)
}
</script>

<template>
  <article class="card course-card">
    <div class="card-body">
      <h3 class="course-title">{{ course.title }}</h3>
      <p class="course-desc">{{ course.description }}</p>
      <p class="meta">
        <span class="duration">{{ course.duration }}</span>
        <span class="seats" v-if="course.seatsAvailable > 0">{{ course.seatsAvailable }} seats</span>
        <span class="sold-out" v-else>Sold Out</span>
      </p>
    </div>

    <div class="card-footer">
      <div class="price">\R{{ course.price.toFixed(2) }}</div>
      <button
        class="btn"
        :disabled="course.seatsAvailable <= 0"
        @click="handleAdd"
      >
        {{ course.seatsAvailable <= 0 ? 'Sold Out' : 'Add to Cart' }}
      </button>
    </div>
  </article>
</template>

<style scoped>
.course-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  border: 1px solid #e6e6e6;
  border-radius: 8px;
  padding: 12px;
  background: #fff;
  box-shadow: 0 1px 3px rgba(0,0,0,0.04);
}
.course-title { margin: 0 0 6px 0; font-size: 1.05rem; }
.course-desc { color: #555; font-size: 0.92rem; margin-bottom: 8px; }
.meta { font-size: 0.85rem; color: #777; display:flex; gap:10px; }
.card-footer { display:flex; justify-content:space-between; align-items:center; margin-top:10px; }
.price { font-weight:700; }
.btn {
  border: none;
  background: #2f8f5b;
  color: white;
  padding: 8px 10px;
  border-radius: 6px;
  cursor: pointer;
}
.btn:disabled { background: #ccc; cursor: not-allowed; }
.sold-out { color: #c23; font-weight: 600; }
</style>