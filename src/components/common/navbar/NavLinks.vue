<template>
    <ul :class="direction === 'vertical' ? 'flex flex-col gap-2' : 'flex gap-8'">
      <li v-for="link in links" :key="link.label" class="group relative">
        <a :href="link.href" class="hover:text-blue-500 dark:text-white">
          {{ link.label }}
        </a>
  
        <!-- Sublinks dropdown for desktop -->
        <ul
          v-if="link.sublinks && direction === 'horizontal'"
          class="absolute left-0 mt-2 bg-white dark:bg-gray-800 shadow-lg rounded-md p-2 hidden group-hover:block min-w-[120px]"
        >
          <li v-for="sublink in link.sublinks" :key="sublink.label">
            <a :href="sublink.href" class="block px-2 py-1 hover:bg-gray-100 dark:hover:bg-gray-700 rounded">
              {{ sublink.label }}
            </a>
          </li>
        </ul>
  
        <!-- Sublinks for vertical/mobile -->
        <ul
          v-if="link.sublinks && direction === 'vertical'"
          class="ml-3 mt-1 flex flex-col gap-1"
        >
          <li v-for="sublink in link.sublinks" :key="sublink.label">
            <a :href="sublink.href" class="block px-2 py-1 hover:bg-gray-100 dark:hover:bg-gray-700 dark:text-white rounded">
              {{ sublink.label }}
            </a>
          </li>
        </ul>
      </li>
    </ul>
  </template>
  
  <script setup>
  const props = defineProps({
    links: { type: Array, default: () => [] },
    direction: { type: String, default: 'horizontal' }, // horizontal or vertical
  })
  </script>
  