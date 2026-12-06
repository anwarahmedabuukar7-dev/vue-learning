<script setup>
import { ref, computed } from 'vue'

import Navbar from './components/navbar.vue'
import HeroSection from './components/HeroSection.vue'
import Features from './components/Features.vue'
import Products from './components/products.vue'
import ExperienceSection from './components/ExperienceSection.vue'

// Cart
const cartItems = ref([])
const showOrderForm = ref(false)

// Customer Information
const customer = ref({
  name: '',
  phone: '',
  email: '',
  address: '',
  city: '',
})

// Cart Count
const cartCount = computed(() => {
  return cartItems.value.length
})

// Total Price
const totalPrice = computed(() => {
  return cartItems.value.reduce(
    (total, item) => total + item.price,
    0
  )
})

// Add Product
function addToCart(product) {
  cartItems.value.push(product)
}

// Remove Product
function removeFromCart(index) {
  cartItems.value.splice(index, 1)
}

// Place Order
function placeOrder() {
  if (cartItems.value.length === 0) {
    alert('Your cart is empty!')
    return
  }

  // Phone Number Validation
  const phone = customer.value.phone.trim()

  const validPhone = /^\+?[0-9]{7,15}$/.test(phone)

  if (!validPhone) {
    alert('Please enter a valid phone number.')
    return
  }

  // Products
  const products = cartItems.value
    .map(item => `${item.name} - $${item.price}`)
    .join('\n')

  // WhatsApp Message
  const message = `
PANTO FURNITURE ORDER

Name: ${customer.value.name}
Phone: ${customer.value.phone}
Email: ${customer.value.email}
Address: ${customer.value.address}
City: ${customer.value.city}

Products:
${products}

Total: $${totalPrice.value}
`

  // Customer's Phone Number
  const whatsappNumber = phone.replace('+', '')

  // Open WhatsApp
  const whatsappUrl =
    `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(message)}`

  window.open(whatsappUrl, '_blank')
}
</script>

<template>
  <main class="min-h-screen bg-[#f5f5f5]">
    <div class="mx-auto max-w-[1200px] overflow-hidden bg-white">

      <!-- Navbar -->
      <Navbar
        :cart-count="cartCount"
        :cart-items="cartItems"
        :total-price="totalPrice"
        @remove-item="removeFromCart"
        @checkout="showOrderForm = true"
      />

      <!-- Website Sections -->
      <HeroSection />

      <Features />

      <Products @add-to-cart="addToCart" />

      <ExperienceSection />

      <!-- Order Form -->
      <div
        v-if="showOrderForm"
        class="fixed inset-0 z-50 flex items-center justify-center bg-black/60 p-4"
      >
        <div
          class="max-h-[90vh] w-full max-w-lg overflow-y-auto rounded-2xl bg-white p-7"
        >

          <!-- Form Header -->
          <div class="mb-6 flex items-center justify-between">
            <h2 class="text-2xl font-bold">
              Complete Your Order
            </h2>

            <button
              @click="showOrderForm = false"
              class="text-2xl text-gray-500"
            >
              ×
            </button>
          </div>

          <!-- Customer Form -->
          <form
            @submit.prevent="placeOrder"
            class="space-y-4"
          >

            <input
              v-model="customer.name"
              type="text"
              placeholder="Full Name"
              required
              class="w-full rounded-lg border p-3"
            />

            <input
              v-model="customer.phone"
              type="tel"
              placeholder="Phone Number (e.g. +252612345678)"
              pattern="\+?[0-9]{7,15}"
              title="Enter 7 to 15 digits, with an optional + at the beginning."
              required
              class="w-full rounded-lg border p-3"
            />

            <input
              v-model="customer.email"
              type="email"
              placeholder="Email Address"
              required
              class="w-full rounded-lg border p-3"
            />

            <input
              v-model="customer.address"
              type="text"
              placeholder="Home Address"
              required
              class="w-full rounded-lg border p-3"
            />

            <input
              v-model="customer.city"
              type="text"
              placeholder="City"
              required
              class="w-full rounded-lg border p-3"
            />

            <!-- Total Price -->
            <div class="rounded-lg bg-gray-100 p-4">
              <p class="font-semibold">
                Total Price
              </p>

              <p class="text-2xl font-bold text-orange-500">
                ${{ totalPrice }}
              </p>
            </div>

            <!-- Submit Button -->
            <button
              type="submit"
              class="w-full rounded-full bg-orange-500 py-3 font-bold text-white hover:bg-orange-600"
            >
              Place Order via WhatsApp
            </button>

          </form>
        </div>
      </div>

    </div>
  </main>
</template>
