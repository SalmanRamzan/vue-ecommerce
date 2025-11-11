<template>
    <footer class="bg-gray-100 dark:bg-gray-900 text-gray-700 dark:text-gray-300 py-10 mt-16">
      <div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-4 gap-8 px-6">
        <div>
          <h2 class="font-semibold text-lg text-gray-900 dark:text-white mb-3">{{ brand }}</h2>
          <p class="text-sm leading-relaxed">{{ description }}</p>
        </div>
  
        <div v-for="(col, i) in columns" :key="i">
          <h3 class="font-semibold text-gray-900 dark:text-white mb-3">{{ col.title }}</h3>
          <ul class="space-y-2">
            <li
              v-for="(link, j) in col.links"
              :key="j"
              class="hover:text-blue-600 dark:hover:text-blue-400 transition"
            >
              <a :href="link.href">{{ link.label }}</a>
            </li>
          </ul>
        </div>
      </div>
  
      <div class="text-center mt-8 text-sm text-gray-500 dark:text-gray-400 border-t border-gray-200 dark:border-gray-800 pt-4">
        © {{ new Date().getFullYear() }} {{ brand }}. All rights reserved.
      </div>
    </footer>
  </template>
  
  <script setup>
  const props = defineProps({
    brand: { type: String, default: 'MyStore' },
    description: {
      type: String,
      default: 'Your go-to shop for premium products, comfort, and value.',
    },
    columns: {
      type: Array,
      default: () => [
        {
          title: 'Quick Links',
          links: [
            { label: 'Home', href: '#' },
            { label: 'Shop', href: '#' },
            { label: 'About', href: '#' },
            { label: 'Contact', href: '#' },
          ],
        },
        {
          title: 'Customer Care',
          links: [
            { label: 'FAQ', href: '#' },
            { label: 'Privacy Policy', href: '#' },
            { label: 'Terms of Service', href: '#' },
          ],
        },
        {
          title: 'Socials',
          links: [
            { label: 'Facebook', href: '#' },
            { label: 'Instagram', href: '#' },
            { label: 'Twitter', href: '#' },
          ],
        },
      ],
    },
  })
  </script>
  