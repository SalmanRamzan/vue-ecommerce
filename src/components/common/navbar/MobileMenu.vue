<template>
    <transition name="slide">
      <div v-if="open" class="fixed inset-0 z-40 bg-black/40 backdrop-blur-sm flex">
        <aside class="bg-white dark:bg-gray-900 w-72 max-w-[80%] p-5 flex flex-col h-full shadow-lg animate-slideIn">
          <div class="flex items-center justify-between mb-4">
            <Brand :brand="brand" :logo="logo" />
            <button @click="$emit('close')" class="p-2 text-gray-700 dark:text-gray-200">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6" fill="none"
                viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
              </svg>
            </button>
          </div>
  
          <hr class="border-gray-200 dark:border-gray-700 mb-4" />
  
          <!-- Pass vertical prop for mobile layout -->
          <NavLinks :links="links" direction="vertical" @click="$emit('close')" />
  
          <hr class="border-gray-200 dark:border-gray-700 mt-4 mb-4" />
  
          <NavIcons
            v-if="icons"
            :showSearch="icons.search"
            :showWishlist="icons.wishlist"
            :showCart="icons.cart"
            :showThemeToggle="icons.themeToggle"
            @toggleDark="$emit('toggleDark')"
            class="mt-auto flex justify-start"
          />
        </aside>
      </div>
    </transition>
  </template>
  
  <script setup>
  import Brand from './Brand.vue'
  import NavLinks from './NavLinks.vue'
  import NavIcons from './NavIcons.vue'
  
  const props = defineProps({
    open: Boolean,
    brand: String,
    logo: String,
    links: Array,
    icons: Object,
  })
  </script>
  
  <style scoped>
  .slide-enter-active,
  .slide-leave-active {
    transition: all 0.3s ease;
  }
  .slide-enter-from,
  .slide-leave-to {
    opacity: 0;
    transform: translateX(-100%);
  }
  .animate-slideIn {
    animation: slideIn 0.3s ease forwards;
  }
  @keyframes slideIn {
    from { transform: translateX(-100%); }
    to { transform: translateX(0); }
  }
  </style>
  