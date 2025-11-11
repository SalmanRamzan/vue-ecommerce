<template>
    <div class="flex items-center gap-3 text-gray-700 dark:text-gray-200">
      <!-- 🔍 Search -->
      <button
        v-if="showSearch"
        class="p-2 rounded-lg hover:bg-gray-100 dark:hover:bg-gray-800 transition"
        aria-label="Search"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          class="w-5 h-5"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
          stroke-width="2"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M21 21l-4.35-4.35M16.65 16.65A7.5 7.5 0 1116.65 2.5a7.5 7.5 0 010 14.15z"
          />
        </svg>
      </button>
  
      <!-- 💖 Wishlist -->
      <button
        v-if="showWishlist"
        class="p-2 rounded-lg hover:bg-gray-100 dark:hover:bg-gray-800 transition"
        aria-label="Wishlist"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          class="w-5 h-5"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
          stroke-width="2"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M4.318 6.318a4.5 4.5 0 016.364 0L12 7.636l1.318-1.318a4.5 4.5 0 116.364 6.364L12 21.364l-7.682-7.682a4.5 4.5 0 010-6.364z"
          />
        </svg>
      </button>
  
      <!-- 🛍️ Shopping Bag -->
      <button
        v-if="showCart"
        class="p-2 rounded-lg hover:bg-gray-100 dark:hover:bg-gray-800 transition"
        aria-label="Cart"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          class="w-5 h-5"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
          stroke-width="2"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13l-1.5 6H19m-9 0a1 1 0 100 2 1 1 0 000-2m8 0a1 1 0 100 2 1 1 0 000-2"
          />
        </svg>
      </button>
  
      <!-- 🌗 Theme Toggle -->
      <button
        v-if="showThemeToggle"
        @click="$emit('toggleDark')"
        class="p-2 rounded-lg hover:bg-gray-100 dark:hover:bg-gray-800 transition"
        aria-label="Toggle Theme"
      >
        <!-- Sun -->
        <svg
          v-if="isDark"
          xmlns="http://www.w3.org/2000/svg"
          class="w-5 h-5 text-yellow-400"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
          stroke-width="2"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M12 3v1m0 16v1m8.66-9h1M3.34 12h1m12.02 5.66l.7.7M7.34 6.34l.7.7m0 10.62l-.7.7m10.62-10.62l-.7.7M12 8a4 4 0 100 8 4 4 0 000-8z"
          />
        </svg>
  
        <!-- Moon -->
        <svg
          v-else
          xmlns="http://www.w3.org/2000/svg"
          class="w-5 h-5"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
          stroke-width="2"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M21 12.79A9 9 0 1111.21 3 7 7 0 0021 12.79z"
          />
        </svg>
      </button>
    </div>
  </template>
  
  <script setup>
  import { ref } from 'vue'
  
  const props = defineProps({
    showSearch: Boolean,
    showWishlist: Boolean,
    showCart: Boolean,
    showThemeToggle: Boolean,
  })
  
  const isDark = ref(document.documentElement.classList.contains('dark'))
  </script>
  