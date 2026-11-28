
<script setup>
import { ref } from 'vue'

import Navbar from './components/navbar.vue'
import HeroSection from './components/HeroSection.vue'
import Features from './components/Features.vue'
import Products from './components/products.vue'
import ExperienceSection from './components/ExperienceSection.vue'

const cartCount = ref(0)

function addToCart() {
  cartCount.value++
}
</script>

<template>
  <main class="min-h-screen bg-[#f5f5f5]">
    <div class="mx-auto max-w-[1200px] overflow-hidden bg-white">

      <Navbar :cart-count="cartCount" />

      <HeroSection />

      <Features />

      <Products @add-to-cart="addToCart" />

      <ExperienceSection />

    </div>
  </main>
</template>
