
<script setup>
const products = [
  {
    name: 'Sakarias Armchair',
    category: 'Chair',
    price: '$392',
    image: '/chair-1.jpeg.jpeg',
  },
  {
    name: 'Baltsar Chair',
    category: 'Chair',
    price: '$299',
    image: '/chair-2.jpeg.jpeg',
  },
  {
    name: 'Anjay Chair',
    category: 'Chair',
    price: '$519',
    image: '/chair-3.jpeg.jpeg',
  },
  {
    name: 'Nyantuy Chair',
    category: 'Chair',
    price: '$921',
    image: '/chair-4.jpeg.jpeg',
  },
]
</script>

<template>
  <section id="products" class="bg-[#f7f7f7] px-6 py-20 md:px-14">
    <h2 class="mb-12 text-center text-3xl font-bold text-gray-900">
      Best Selling Products
    </h2>

    <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
      <div
        v-for="product in products"
        :key="product.name"
        class="overflow-hidden rounded-xl bg-white shadow-sm"
      >
        <div class="flex h-56 items-center justify-center bg-[#eeeeee] p-5">
          <img
            :src="product.image"
            :alt="product.name"
            class="h-full w-full object-contain"
          />
        </div>

        <div class="p-5">
          <p class="text-xs text-gray-400">{{ product.category }}</p>

          <h3 class="mt-2 font-bold text-gray-900">
            {{ product.name }}
          </h3>

          <div class="mt-5 flex items-center justify-between">
            <span class="font-bold text-gray-900">
              {{ product.price }}
            </span>

            <button
              class="flex h-9 w-9 items-center justify-center rounded-full bg-gray-900 text-xl text-white"
              aria-label="Add to cart"
            >
              +
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
