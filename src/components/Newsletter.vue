<template>
    <section class="bg-gray-100 dark:bg-gray-800 py-12 px-4 md:px-6 rounded-lg shadow-lg max-w-7xl mx-auto text-center">
      <h2 class="text-2xl md:text-3xl font-bold text-gray-900 dark:text-white mb-4">
        Subscribe to our Newsletter
      </h2>
      <p class="text-gray-600 dark:text-gray-300 mb-6">
        Get the latest updates on new products, sales, and exclusive offers.
      </p>
  
      <form @submit.prevent="subscribe" class="flex flex-col sm:flex-row items-center justify-center gap-3">
        <input
          v-model="email"
          type="email"
          placeholder="Enter your email"
          required
          class="w-full sm:w-64 px-4 py-2 rounded-md border border-gray-300 dark:border-gray-600 focus:outline-none focus:ring-2 focus:ring-blue-500 dark:bg-gray-700 dark:text-white"
        />
        <button
          type="submit"
          class="px-6 py-2 bg-blue-600 hover:bg-blue-700 text-white font-semibold rounded-md transition"
        >
          Subscribe
        </button>
      </form>
  
      <p v-if="message" :class="{'text-green-500': success, 'text-red-500': !success}" class="mt-4">
        {{ message }}
      </p>
    </section>
  </template>
  
  <script setup>
  import { ref } from 'vue'
  
  const email = ref('')
  const message = ref('')
  const success = ref(false)
  
  const subscribe = () => {
    // Simple validation
    const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
    if (!emailPattern.test(email.value)) {
      message.value = 'Please enter a valid email address.'
      success.value = false
      return
    }
  
    // Here you can integrate an API to store the email
    // For now, just simulate success
    message.value = `Thank you for subscribing, ${email.value}!`
    success.value = true
    email.value = ''
  }
  </script>
  
  <style scoped>
  </style>
  