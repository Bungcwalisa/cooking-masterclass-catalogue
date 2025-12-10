<script setup>
import { defineProps, defineEmits, ref, watch } from 'vue'

const props = defineProps({
  item: { type: Object, required: true }, // { id, title, price, qty }
  course: { type: Object } // may be undefined
})

const emit = defineEmits(['remove', 'updateQty'])

const localQty = ref(props.item.qty)

// keep local qty synced with parent changes
watch(() => props.item.qty, (v) => { localQty.value = v })

function increment() {
  const max = props.course ? props.course.seatsAvailable : Infinity
  if (localQty.value < max) {
    localQty.value++
    emit('updateQty', props.item.id, localQty.value)
  }
}
function decrement() {
  if (localQty.value > 1) {
    localQty.value--
    emit('updateQty', props.item.id, localQty.value)
  }
}
function onInput(e) {
  let v = Math.floor(Number(e.target.value) || 1)
  if (v < 1) v = 1
  const max = props.course ? props.course.seatsAvailable : Infinity
  if (v > max) v = max
  localQty.value = v
  emit('updateQty', props.item.id, localQty.value)
}
function removeItem() {
  emit('remove', props.item.id)
}
</script>

<template>
  <div class="cart-item">
    <div class="left">
      <div class="title">{{ item.title }}</div>
      <div class="price">\R{{ (item.price).toFixed(2) }} each</div>
    </div>

    <div class="right">
      <div class="qty-control">
        <button @click="decrement" :disabled="localQty <= 1">−</button>
        <input type="number" :value="localQty" min="1" :max="course?.seatsAvailable || 999" @input="onInput" />
        <button @click="increment" :disabled="course && localQty >= course.seatsAvailable">+</button>
      </div>

      <div class="line-total">\R{{ (Math.round(item.price * item.qty * 100) / 100).toFixed(2) }}</div>

      <button class="remove" @click="removeItem" title="Remove">✕</button>
    </div>
  </div>
</template>

<style scoped>
.cart-item {
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding: 8px 6px;
  border-bottom: 1px dashed #eee;
}
.left { max-width: 55%; }
.title { font-weight: 600; margin-bottom:4px; }
.price { font-size:0.9rem; color:#666; }
.right { display:flex; align-items:center; gap:8px; }
.qty-control { display:flex; align-items:center; gap:6px; }
.qty-control button { width:28px; height:28px; border-radius:6px; border:1px solid #ddd; background:#fff; cursor:pointer; }
.qty-control input { width:56px; padding:6px; text-align:center; border:1px solid #ddd; border-radius:6px; }
.line-total { min-width:80px; text-align:right; font-weight:600; }
.remove { border: none; background: transparent; color:#c44; font-size:1.1rem; cursor:pointer; padding:4px;}
</style>