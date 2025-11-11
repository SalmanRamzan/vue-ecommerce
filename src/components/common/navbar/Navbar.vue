<template>
    <header :class="headerClasses">
      <nav class="max-w-7xl mx-auto flex items-center justify-between px-4 md:px-6 py-3">
        <!-- Left side (Mobile: menu + brand/logo) -->
        <div class="flex items-center gap-3">
          <!-- Mobile Menu Button -->
          <button
            @click="mobileOpen = true"
            class="md:hidden p-2 rounded-lg bg-gray-100 dark:bg-gray-800 text-gray-700 dark:text-gray-200"
          >
            <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6" fill="none"
              viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round"
                d="M4 6h16M4 12h16M4 18h16"/>
            </svg>
          </button>
  
          <!-- Brand -->
          <Brand :brand="brand" :logo="logo" :href="brandHref" />
        </div>
  
        <!-- Desktop Nav Links -->
        <NavLinks :links="links" class="hidden md:flex" />
  
        <!-- Right side (Icons) -->
        <NavIcons
          v-if="icons"
          :showSearch="icons.search"
          :showWishlist="icons.wishlist"
          :showCart="icons.cart"
          :showThemeToggle="icons.themeToggle"
          @toggleDark="toggleDark"
          class="flex"
        />
      </nav>
  
      <!-- Mobile Drawer -->
      <MobileMenu
        :open="mobileOpen"
        :brand="brand"
        :logo="logo"
        :links="links"
        :icons="icons"
        @close="mobileOpen = false"
        @toggleDark="toggleDark"
      />
    </header>
  </template>
  
  <script setup>
  import { ref, computed, onMounted } from 'vue'
  import Brand from './Brand.vue'
  import NavLinks from './NavLinks.vue'
  import NavIcons from './NavIcons.vue'
  import MobileMenu from './MobileMenu.vue'
  
  const props = defineProps({
    brand: String,
    logo: String,
    brandHref: { type: String, default: '/' },
    links: { type: Array, default: () => [] },
    icons: { type: Object, default: () => ({}) },
    fixed: { type: Boolean, default: true },
  })
  
  const mobileOpen = ref(false)
  const isDark = ref(false)
  
  const toggleDark = () => {
    isDark.value = !isDark.value
    document.documentElement.classList.toggle('dark', isDark.value)
    localStorage.setItem('theme', isDark.value ? 'dark' : 'light')
  }
  
  onMounted(() => {
    isDark.value = localStorage.getItem('theme') === 'dark'
    document.documentElement.classList.toggle('dark', isDark.value)
  })
  
  const headerClasses = computed(() =>
    props.fixed
      ? 'fixed top-0 left-0 w-full bg-white/80 dark:bg-gray-900/80 backdrop-blur-md shadow-sm z-50'
      : 'relative bg-white dark:bg-gray-900'
  )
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
  