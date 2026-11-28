
<template>
  <section
    class="relative flex min-h-[700px] items-center justify-center overflow-hidden text-center text-white"
  >
    <!-- Background Image -->
    <img
      src="/hero-sofa.jpeg.jpeg"
      alt="Panto furniture sofa"
      class="absolute inset-0 h-full w-full object-cover"
    />

    <!-- Dark Overlay -->
    <div class="absolute inset-0 bg-black/30"></div>

    <!-- Hero Content -->
    <div class="relative z-10 mx-auto max-w-3xl px-6 pt-20">
      <h1 class="text-4xl font-bold leading-tight md:text-6xl">
        Make Your Interior More
        <span class="block">Minimalistic & Modern</span>
      </h1>

      <p class="mx-auto mt-6 max-w-xl text-sm text-white/80 md:text-lg">
        Turn your room with panto into a lot more minimalist
        and modern with ease and speed.
      </p>

      <!-- Search -->
      <div
        class="mx-auto mt-10 flex max-w-md items-center rounded-full border border-white/40 bg-white/20 p-2 backdrop-blur-md"
      >
        <input
          type="text"
          placeholder="Search furniture..."
          class="w-full bg-transparent px-5 text-sm text-white outline-none placeholder:text-white/80"
        />

        <button
          class="flex h-11 w-11 shrink-0 items-center justify-center rounded-full bg-amber-500 text-white transition hover:bg-amber-600"
          aria-label="Search furniture"
        >
          🔍
        </button>
      </div>
    </div>
  </section>
</template>
