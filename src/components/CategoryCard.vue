<template>
    <div class="bg-white dark:bg-gray-800 shadow hover:shadow-lg rounded-lg overflow-hidden transition cursor-pointer">
      <img :src="image" :alt="name" class="w-full h-40 object-cover" />
      <div class="p-4 text-center">
        <h3 class="text-lg font-semibold text-gray-900 dark:text-white">{{ name }}</h3>
      </div>
    </div>
  </template>
  
  <script setup>
  defineProps({
    name: String,
    image: String
  })
  </script>
  