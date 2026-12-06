
<script setup>
const emit = defineEmits(['add-to-cart'])

const products = [
  {
    id: 1,
    name: 'Sakarias Armchair',
    category: 'Chair',
    price: 392,
    image: '/chair-1.jpeg.jpeg',
    rating: 5,
  },
  {
    id: 2,
    name: 'Baltsar Chair',
    category: 'Chair',
    price: 299,
    image: '/chair-2.jpeg.jpeg',
    rating: 5,
  },
  {
    id: 3,
    name: 'Anjay Chair',
    category: 'Chair',
    price: 519,
    image: '/chair-3.jpeg.jpeg',
    rating: 5,
  },
  {
    id: 4,
    name: 'Nyantuy Chair',
    category: 'Chair',
    price: 921,
    image: '/chair-4.jpeg.jpeg',
    rating: 5,
  },
]

const categories = ['Chair', 'Beds', 'Sofa', 'Lamps']
</script>

<template>
  <section id="products" class="bg-[#f7f7f7] px-6 py-20 md:px-14">

    <h2 class="mb-6 text-center text-3xl font-bold text-gray-900">
      Best Selling Product
    </h2>

    <div class="mb-10 flex items-center justify-center gap-5">
      <button
        v-for="category in categories"
        :key="category"
        class="rounded-full px-3 py-2 text-sm text-gray-700 transition hover:bg-white hover:shadow-sm"
      >
        {{ category }}
      </button>
    </div>

    <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-4">

      <div
        v-for="product in products"
        :key="product.id"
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

          <p class="text-xs text-gray-400">
            {{ product.category }}
          </p>

          <h3 class="mt-2 font-bold text-gray-900">
            {{ product.name }}
          </h3>

          <div class="mt-2 flex gap-1 text-amber-400">
            <span v-for="star in product.rating" :key="star">
              ★
            </span>
          </div>

          <div class="mt-4 flex items-center justify-between">

            <span class="font-bold text-gray-900">
              ${{ product.price }}
            </span>

            <button
              @click="emit('add-to-cart', product)"
              class="flex h-9 w-9 items-center justify-center rounded-full bg-gray-900 text-xl text-white transition hover:bg-amber-500"
            >
              +
            </button>

          </div>
        </div>
      </div>
    </div>

    <div class="mt-8 text-center">
      <a
        href="#products"
        class="text-sm font-medium text-amber-500 transition hover:text-amber-600"
      >
        View All →
      </a>
    </div>

  </section>
</template>
