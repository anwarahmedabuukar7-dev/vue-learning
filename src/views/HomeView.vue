<script setup>
import { ref, computed } from 'vue'

const cart = ref(0)
const search = ref('')

const categories = ['Chair', 'Beds', 'Sofa', 'Lamp']
const activeCategory = ref('Chair')

const products = [
  {
    id: 1,
    name: 'Sakarias Armchair',
    category: 'Chair',
    price: 392,
    image: '/chair-1.jpeg.jpeg'
  },
  {
    id: 2,
    name: 'Baltsar Chair',
    category: 'Chair',
    price: 299,
    image: '/chair-2.jpeg.jpeg'
  },
  {
    id: 3,
    name: 'Anjay Chair',
    category: 'Chair',
    price: 519,
    image: '/chair-3.jpeg.jpeg'
  },
  {
    id: 4,
    name: 'Nyantuy Chair',
    category: 'Chair',
    price: 921,
    image: '/chair-4.jpeg.jpeg'
  }
]

const filteredProducts = computed(() => {
  return products.filter((product) => {
    const categoryMatch = product.category === activeCategory.value

    const searchMatch = product.name
      .toLowerCase()
      .includes(search.value.toLowerCase())

    return categoryMatch && searchMatch
  })
})

function addToCart() {
  cart.value++
}
</script>

<template>
  <main class="min-h-screen bg-white text-slate-900">

    <!-- Hero Section -->
    <section
      class="relative min-h-[700px] bg-cover bg-center"
      style="background-image: url('/hero-sofa.jpeg.jpeg')"
    >
      <div class="absolute inset-0 bg-black/40"></div>

      <!-- Navbar -->
      <nav class="relative z-10 mx-auto flex max-w-7xl items-center justify-between px-6 py-8 text-white">
        <h1 class="text-3xl font-bold tracking-widest">
          Panto
        </h1>

        <div class="hidden items-center gap-10 md:flex">
          <a href="#" class="transition hover:text-orange-400">Furniture</a>
          <a href="#" class="transition hover:text-orange-400">Shop</a>
          <a href="#" class="transition hover:text-orange-400">About Us</a>
          <a href="#" class="transition hover:text-orange-400">Contact</a>
        </div>

        <button class="relative rounded-full border border-white/30 p-3">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            fill="none"
            viewBox="0 0 24 24"
            stroke-width="1.7"
            stroke="currentColor"
            class="h-6 w-6"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M2.25 3h1.5l2.1 12.2a2 2 0 002 1.65h9.8a2 2 0 001.95-1.55L21 8.25H5.1"
            />
            <circle cx="9" cy="20" r="1" />
            <circle cx="18" cy="20" r="1" />
          </svg>

          <span class="absolute -right-1 -top-1 flex h-5 w-5 items-center justify-center rounded-full bg-orange-500 text-xs">
            {{ cart }}
          </span>
        </button>
      </nav>

      <!-- Hero Content -->
      <div class="relative z-10 mx-auto flex max-w-4xl flex-col items-center px-6 pt-24 text-center text-white">
        <h2 class="text-4xl font-bold leading-tight md:text-6xl">
          Make Your Interior More
          Minimalistic & Modern
        </h2>

        <p class="mt-6 max-w-xl text-lg text-white/80">
          Turn your room with panto into a lot more minimalist
          and modern with ease and speed.
        </p>

        <div class="mt-10 flex w-full max-w-md items-center rounded-full border border-white/40 bg-white/20 p-2 backdrop-blur-sm">
          <input
            v-model="search"
            type="text"
            placeholder="Search furniture..."
            class="w-full bg-transparent px-4 text-white outline-none placeholder:text-white/80"
          />

          <button class="rounded-full bg-orange-500 p-3 transition hover:bg-orange-600">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              fill="none"
              viewBox="0 0 24 24"
              stroke-width="2"
              stroke="currentColor"
              class="h-5 w-5 text-white"
            >
            
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="m21 21-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z"
              />
            </svg>
          </button>
        </div>
      </div>
    </section>

    <!-- Why Choosing Us -->
    <section class="mx-auto grid max-w-7xl gap-10 px-6 py-24 md:grid-cols-4">
      <div>
        <h2 class="text-3xl font-bold leading-snug">
          Why <br />
          Choosing Us
        </h2>
      </div>

      <div>
        <h3 class="mb-4 text-xl font-bold">Luxury facilities</h3>
        <p class="leading-7 text-slate-500">
          The advantage of hiring a workspace with us is that
          give you comfortable service and beautiful furniture.
        </p>
        <a href="#" class="mt-5 inline-block font-semibold text-orange-500">
          More Info
        </a>
      </div>

      <div>
        <h3 class="mb-4 text-xl font-bold">Affordable Price</h3>
        <p class="leading-7 text-slate-500">
          You can get high quality furniture with affordable
          prices for your home.
        </p>
        <a href="#" class="mt-5 inline-block font-semibold text-orange-500">
          More Info
        </a>
      </div>

      <div>
        <h3 class="mb-4 text-xl font-bold">Many Choices</h3>
        <p class="leading-7 text-slate-500">
          We provide many styles and choices to make your
          interior more beautiful.
        </p>
        <a href="#" class="mt-5 inline-block font-semibold text-orange-500">
          More Info
        </a>
      </div>
    </section>

    <!-- Best Selling Products -->
    <section class="bg-slate-100 px-6 py-20">
      <div class="mx-auto max-w-7xl">

        <h2 class="mb-10 text-center text-4xl font-bold">
          Best Selling Product
        </h2>

        <!-- Categories -->
        <div class="mx-auto mb-12 flex w-fit flex-wrap justify-center gap-2 rounded-full bg-white p-2">
          <button
            v-for="category in categories"
            :key="category"
            @click="activeCategory = category"
            class="rounded-full px-6 py-3 transition"
            :class="activeCategory === category
              ? 'bg-slate-900 text-white'
              : 'text-slate-600 hover:bg-slate-200'"
          >
            {{ category }}
          </button>
        </div>

        <!-- Product Cards -->
        <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
          <div
            v-for="product in filteredProducts"
            :key="product.id"
            class="overflow-hidden rounded-xl bg-white shadow-sm transition hover:-translate-y-2 hover:shadow-lg"
          >
            <div class="flex h-64 items-center justify-center bg-slate-200 p-5">
              <img
                :src="product.image"
                :alt="product.name"
                class="h-full w-full object-contain"
              />
            </div>

            <div class="p-5">
              <p class="text-sm text-slate-400">
                {{ product.category }}
              </p>

              <h3 class="mt-2 text-lg font-bold">
                {{ product.name }}
              </h3>

              <div class="mt-5 flex items-center justify-between">
                <p class="text-xl font-bold">
                  ${{ product.price }}
                </p>

                <button
                  @click="addToCart"
                  class="rounded-full bg-slate-900 px-5 py-2 text-white transition hover:bg-orange-500"
                >
                  +
                </button>
              </div>
            </div>
          </div>
        </div>

        <div
          v-if="filteredProducts.length === 0"
          class="py-10 text-center text-slate-500"
        >
          No products found.
        </div>

        <div class="mt-12 text-center">
          <button class="font-semibold text-orange-500 transition hover:text-orange-600">
            View All Products →
          </button>
        </div>

      </div>
    </section>

    <!-- Experience Section -->
    <section class="mx-auto grid max-w-7xl items-center gap-12 px-6 py-24 md:grid-cols-2">

      <div class="overflow-hidden rounded-2xl">
        <img
          src="/experience-room.jpeg.jpeg"
          alt="Modern living room"
          class="h-[450px] w-full object-cover"
        />
      </div>

      <div>
        <p class="mb-4 font-semibold uppercase tracking-widest text-orange-500">
          Experiences
        </p>

        <h2 class="text-4xl font-bold leading-tight">
          We Provide You The Best Experience
        </h2>

        <p class="mt-6 leading-8 text-slate-500">
          You don't have to worry about the result because all
          of these interiors are made by people who are
          professionals in their fields with an elegant and
          luxurious style.
        </p>

        <a href="#" class="mt-8 inline-block font-semibold text-orange-500">
          More Info →
        </a>
      </div>

    </section>

    <!-- Footer -->
    <footer class="bg-slate-900 px-6 py-12 text-white">
      <div class="mx-auto flex max-w-7xl flex-col items-center justify-between gap-6 md:flex-row">
        <h2 class="text-3xl font-bold tracking-widest">
          Panto
        </h2>

        <p class="text-sm text-slate-400">
          Copyright © 2026 Panto. All rights reserved.
        </p>
      </div>
    </footer>

  </main>
</template>
Waan helay code-kaaga. Aad baad u fiican tahay! Waxaan arkay in qaybta kuraastu hore u shaqaynayso, laakiin hal arrin ayaa dhiman.

Hadda marka qofku riixo +, tirada Cart-ka oo keliya ayaa kordhaysa. Kursiga la doortay lama kaydinayo.

Waxaan rabnaa inaan taas saxno.

TALLAABADA 1: Saxidda Script-ka
Marka hore, qaybta <script setup> ka beddel code-ka Cart-ka.

Hadda waxaad haysataa:

const cart = ref(0)

function addToCart() {
  cart.value++
}

Ku beddel sidan:

const cartItems = ref([])

const cart = computed(() => cartItems.value.length)

const totalPrice = computed(() => {
  return cartItems.value.reduce((total, product) => {
    return total + product.price
  }, 0)
})

function addToCart(product) {
  cartItems.value.push(product)
}