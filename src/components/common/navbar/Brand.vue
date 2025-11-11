<template>
    <a
      :href="href"
      class="flex items-center gap-2 select-none"
    >
      <!-- Logo -->
      <img
        v-if="logo"
        :src="logo"
        alt="Logo"
        class="w-8 h-8 object-contain"
      />
  
      <!-- Brand Text -->
      <span
        class="font-semibold text-lg text-gray-900 dark:text-white tracking-wide"
      >
        {{ brand }}
      </span>
    </a>
  </template>
  
  <script setup>
  defineProps({
    brand: { type: String, default: 'BrandName' },
    logo: { type: String, default: '/favicon.ico' },
    href: { type: String, default: '/' },
  })
  </script>
  