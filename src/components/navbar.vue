<script setup>
import { ref } from 'vue'

// Props
const props = defineProps({
  cartCount: {
    type: Number,
    default: 0,
  },

  cartItems: {
    type: Array,
    default: () => [],
  },

  totalPrice: {
    type: Number,
    default: 0,
  },
})

// Events
const emit = defineEmits([
  'remove-item',
  'checkout',
])

// Cart visibility
const showCart = ref(false)
</script>

<template>
  <nav
    class="absolute left-0 top-0 z-20 flex w-full items-center justify-between px-6 py-6 text-white md:px-14"
  >
    <!-- Logo -->
    <a
      href="#"
      class="text-2xl font-bold tracking-wide"
    >
      Panto
    </a>

    <!-- Navigation Links -->
    <div
      class="hidden items-center gap-9 text-sm md:flex"
    >
      <a
        href="#"
        class="transition hover:text-amber-400"
      >
        Furniture
      </a>

      <a
        href="#products"
        class="transition hover:text-amber-400"
      >
        Shop
      </a>

      <a
        href="#experience"
        class="transition hover:text-amber-400"
      >
        About Us
      </a>

      <a
        href="#contact"
        class="transition hover:text-amber-400"
      >
        Contact
      </a>
    </div>

    <!-- Shopping Cart Button -->
    <button
      @click="showCart = !showCart"
      class="relative text-xl"
      aria-label="Shopping cart"
    >
      🛒

      <span
        class="absolute -right-2 -top-2 flex h-4 w-4 items-center justify-center rounded-full bg-amber-500 text-[10px] text-white"
      >
        {{ cartCount }}
      </span>
    </button>

    <!-- Cart Dropdown -->
    <div
      v-if="showCart"
      class="absolute right-5 top-20 z-50 w-80 rounded-xl bg-white p-5 text-slate-900 shadow-xl md:right-14"
    >
      <h2 class="mb-5 text-xl font-bold">
        Your Cart
      </h2>

      <!-- Cart Items -->
      <div v-if="cartItems.length > 0">

        <div
          v-for="(item, index) in cartItems"
          :key="index"
          class="mb-4 flex items-center gap-3 border-b pb-3"
        >
          <img
            :src="item.image"
            :alt="item.name"
            class="h-14 w-14 rounded-lg bg-slate-100 object-contain"
          />

          <div class="flex-1">
            <h3 class="text-sm font-bold">
              {{ item.name }}
            </h3>

            <p class="text-sm text-orange-500">
              ${{ item.price }}
            </p>
          </div>

          <!-- Remove Button -->
          <button
            @click="emit('remove-item', index)"
            class="text-xs text-red-500"
          >
            Remove
          </button>
        </div>

        <!-- Total Price -->
        <div
          class="flex justify-between border-t pt-4 font-bold"
        >
          <span>Total:</span>

          <span>
            ${{ totalPrice }}
          </span>
        </div>

        <!-- Checkout Button -->
        <button
          @click="emit('checkout'); showCart = false"
          class="mt-5 w-full rounded-full bg-orange-500 py-3 font-semibold text-white transition hover:bg-orange-600"
        >
          Checkout
        </button>

      </div>

      <!-- Empty Cart -->
      <p
        v-else
        class="py-5 text-center text-slate-500"
      >
        Your cart is empty.
      </p>

    </div>
  </nav>
</template>
