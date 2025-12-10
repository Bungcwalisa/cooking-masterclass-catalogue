<script setup>
import { defineProps, defineEmits } from 'vue'
import CourseCard from './CourseCard.vue'

const props = defineProps({
  courses: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['add'])
function onAdd(course) {
  emit('add', course)
}
</script>

<template>
  <div class="catalogue">
    <h2>Available Courses</h2>
    <div class="course-grid">
      <CourseCard
        v-for="course in courses"
        :key="course.id"
        :course="course"
        @add="onAdd"
      />
    </div>
  </div>
</template>

<style scoped>
.catalogue { }
.course-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 12px;
}
</style>