<script setup>
import { ref, computed, watch } from 'vue'
import Catalogue from './components/Catalogue.vue'
import CartPanel from './components/CartPanel.vue'
import { COURSES } from './router/courses.js'

const TAX_RATE = 0.10 // 10% simple tax

// Load cart from localStorage if present
const CART_KEY = 'cooking_masterclass_cart_v1'
const initialCart = JSON.parse(localStorage.getItem(CART_KEY) || '[]')

// cart: array of { id, title, price, qty }
const cart = ref(initialCart)

// Save to localStorage when cart changes
watch(
  cart,
  (newVal) => {
    localStorage.setItem(CART_KEY, JSON.stringify(newVal))
  },
  { deep: true }
)

// Add item to cart or increment
function addToCart(course) {
  if (course.seatsAvailable <= 0) return
  const idx = cart.value.findIndex((i) => i.id === course.id)
  if (idx === -1) {
    cart.value.push({
      id: course.id,
      title: course.title,
      price: course.price,
      qty: 1
    })
  } else {
    // ensure not exceeding available seats
    const currentQty = cart.value[idx].qty
    if (currentQty < course.seatsAvailable) {
      cart.value[idx].qty = currentQty + 1
    }
  }
}

// Remove item entirely
function removeFromCart(itemId) {
  cart.value = cart.value.filter((i) => i.id !== itemId)
}

// Update item quantity (set)
function updateQty(itemId, qty) {
  // ensure integer >=1
  const q = Math.max(1, Math.floor(Number(qty) || 0))
  const idx = cart.value.findIndex((i) => i.id === itemId)
  if (idx === -1) return
  // check seatsAvailable from courses list
  const course = COURSES.find((c) => c.id === itemId)
  if (course) {
    cart.value[idx].qty = Math.min(q, course.seatsAvailable)
  } else {
    cart.value[idx].qty = q
  }
}

// Clear cart
function clearCart() {
  cart.value = []
}

// Computed totals: line totals, subtotal, tax, total
const subtotal = computed(() => {
  // compute decimal-precise sum by adding cents
  let cents = 0
  for (const it of cart.value) {
    // price * qty -> convert to cents to avoid floating imprecision
    const lineCents = Math.round((it.price * 100) * it.qty)
    cents += lineCents
  }
  // back to dollars
  return cents / 100
})

const tax = computed(() => {
  // tax computed on subtotal, round to 2 decimals
  const value = subtotal.value * TAX_RATE
  return Math.round(value * 100) / 100
})

const grandTotal = computed(() => {
  // sum subtotal + tax
  return Math.round((subtotal.value + tax.value) * 100) / 100
})
</script>

<template>
  <div class="app-container">
    <header class="site-header">
      <div class="brand">
        <h1>Cooking Masterclass</h1>
        <p class="tagline">Checkout prototype — add classes, change quantities, see totals</p>
      </div>
    </header>

    <main class="main-grid">
      <section class="catalogue-col">
        <Catalogue
          :courses="COURSES"
          @add="addToCart"
        />
      </section>

      <aside class="cart-col">
        <CartPanel
          :cart="cart"
          :courses="COURSES"
          :subtotal="subtotal"
          :tax="tax"
          :grandTotal="grandTotal"
          @remove="removeFromCart"
          @updateQty="updateQty"
          @clear="clearCart"
        />
      </aside>
    </main>

    <footer class="site-footer">
      <small>Prototype — no payments, no auth. Tax rate: {{ (TAX_RATE * 100).toFixed(0) }}%</small>
    </footer>
  </div>
</template>

<style scoped>
/* small local layout tweaks; main styles in styles.css */
.app-container {
  max-width: 1100px;
  margin: 24px auto;
  padding: 12px;
}
.site-header { margin-bottom: 16px; }
.tagline { color: #555; font-size: 0.95rem; margin-top: 6px; }
.main-grid {
  display: grid;
  grid-template-columns: 1fr 360px;
  gap: 18px;
}
.catalogue-col { }
.cart-col { }
.site-footer { margin-top: 18px; text-align: center; color: #666; }
@media (max-width: 800px) {
  .main-grid { grid-template-columns: 1fr; }
  .cart-col { order: 2; }
}
</style>