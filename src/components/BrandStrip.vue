<template>
    <section class="py-6 bg-white dark:bg-gray-900">
      <div class="max-w-7xl mx-auto overflow-hidden relative">
        <div class="flex animate-scroll whitespace-nowrap gap-20">
          <img v-for="(logo, index) in brands" :key="index" :src="logo" alt="brand logo" class="h-16 object-contain" />
        </div>
      </div>
    </section>
  </template>
  
  <script setup>
  const brands = [
  'https://www.svgrepo.com/show/306500/openai.svg',
  'https://www.svgrepo.com/show/305632/zoom.svg',
  'https://www.svgrepo.com/show/305674/airbnb.svg',
  'https://cdn.worldvectorlogo.com/logos/louis-vuitton-1.svg',
  'https://cdn.worldvectorlogo.com/logos/dior.svg',
  'https://cdn.worldvectorlogo.com/logos/nike-4-2.svg',
  'https://cdn.worldvectorlogo.com/logos/csa-logo.svg',
  'https://cdn.worldvectorlogo.com/logos/gti-1.svg',
  'https://cdn.worldvectorlogo.com/logos/aerospace-73716.svg',
]

  </script>
  
  <style scoped>
  @keyframes scroll {
    0% { transform: translateX(0%); }
    100% { transform: translateX(-50%); }
  }
  
  .animate-scroll {
    display: flex;
    animation: scroll 20s linear infinite;
  }
  </style>
  