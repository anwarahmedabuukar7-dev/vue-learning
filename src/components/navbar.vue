
<script setup>
defineProps({
  cartCount: {
    type: Number,
    default: 0,
  },
})
</script>

<template>
  <nav
    class="absolute left-0 top-0 z-20 flex w-full items-center justify-between px-6 py-6 text-white md:px-14"
  >
    <!-- Logo -->
    <a href="#" class="text-2xl font-bold tracking-wide">
      Panto
    </a>

    <!-- Navigation Links -->
    <div class="hidden items-center gap-9 text-sm md:flex">
      <a href="#" class="transition hover:text-amber-400">
        Furniture
      </a>

      <a href="#products" class="transition hover:text-amber-400">
        Shop
      </a>

      <a href="#experience" class="transition hover:text-amber-400">
        About Us
      </a>

      <a href="#contact" class="transition hover:text-amber-400">
        Contact
      </a>
    </div>

    <!-- Shopping Cart -->
    <button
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
  </nav>
</template>
