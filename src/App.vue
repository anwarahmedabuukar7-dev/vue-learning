
<script setup>
import Navbar from './components/navbar.vue'
import HeroSection from './components/HeroSection.vue'
import Features from './components/Features.vue'
import Products from './components/products.vue'
import ExperienceSection from './components/ExperienceSection.vue'
</script>

<template>
  <main class="min-h-screen bg-[#f5f5f5]">
    <div class="mx-auto max-w-[1100px] bg-white">

      <Navbar />

      <HeroSection />

      <Features />

      <Products />

      <ExperienceSection />

    </div>
  </main>
</template>
