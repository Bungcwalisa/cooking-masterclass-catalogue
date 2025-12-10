<script setup>
import { defineProps, defineEmits, computed } from 'vue'
import CartItem from './CartItem.vue'

const props = defineProps({
  cart: { type: Array, required: true },
  courses: { type: Array, required: true },
  subtotal: { type: Number, required: true },
  tax: { type: Number, required: true },
  grandTotal: { type: Number, required: true }
})

const emit = defineEmits(['remove', 'updateQty', 'clear'])

// helper: show when cart empty
const isEmpty = computed(() => props.cart.length === 0)

function onRemove(id) { emit('remove', id) }
function onUpdateQty(id, qty) { emit('updateQty', id, qty) }
function onClear() { emit('clear') }
</script>

<template>
  <div class="cart-panel">
    <h2>Cart</h2>

    <div v-if="isEmpty" class="empty-state">
      <p>Your cart is empty.</p>
      <p class="muted">Add courses from the catalogue to begin checkout.</p>
    </div>

    <div v-else>
      <div class="items-list">
        <CartItem
          v-for="item in cart"
          :key="item.id"
          :item="item"
          :course="courses.find(c => c.id === item.id)"
          @remove="onRemove"
          @updateQty="onUpdateQty"
        />
      </div>

      <div class="summary">
        <div class="row"><span>Subtotal</span><strong>\R{{ subtotal.toFixed(2) }}</strong></div>
        <div class="row"><span>Tax</span><strong>\R{{ tax.toFixed(2) }}</strong></div>
        <div class="row total"><span>Grand Total</span><strong>\R{{ grandTotal.toFixed(2) }}</strong></div>
      </div>

      <div class="actions">
        <button class="btn-clear" @click="onClear">Clear Cart</button>
        <button class="btn-checkout" disabled>Proceed to Payment (disabled)</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.cart-panel {
  border: 1px solid #e6e6e6;
  padding: 12px;
  border-radius: 8px;
  background: #fff;
  position: sticky;
  top: 12px;
}
.items-list { max-height: 420px; overflow:auto; margin-bottom: 12px; padding-right:6px; }
.summary { border-top: 1px solid #f0f0f0; padding-top: 10px; margin-bottom: 10px; }
.row { display:flex; justify-content:space-between; align-items:center; margin:6px 0; color: #333; }
.total { font-size:1.05rem; }
.actions { display:flex; gap:8px; justify-content:space-between; }
.btn-clear { background: transparent; border:1px solid #ccc; padding: 8px 10px; border-radius:6px; cursor:pointer; }
.btn-checkout { background: #2f8f5b; color: white; border: none; padding: 8px 10px; border-radius:6px; cursor:not-allowed; opacity: 0.9; }
.empty-state { text-align:center; color:#666; padding: 20px 0; }
.muted { font-size:0.9rem; color:#999; }
</style>