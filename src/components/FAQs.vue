<template>
    <section class="max-w-7xl mx-auto px-4 md:px-6 py-12">
      <h2 class="text-2xl md:text-3xl font-bold text-gray-900 dark:text-white mb-8 text-center">
        Frequently Asked Questions
      </h2>
  
      <div class="space-y-4">
        <div 
          v-for="(faq, index) in faqs" 
          :key="index" 
          class="bg-white dark:bg-gray-800 rounded-lg shadow p-4"
        >
          <button 
            @click="toggle(index)" 
            class="w-full text-left flex justify-between items-center text-gray-900 dark:text-white font-semibold focus:outline-none"
          >
            <span>{{ faq.question }}</span>
            <svg 
              :class="{'transform rotate-180': activeIndex === index}" 
              class="w-5 h-5 transition-transform duration-300" 
              fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"
            >
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
            </svg>
          </button>
  
          <transition name="accordion">
            <p 
              v-if="activeIndex === index" 
              class="mt-2 text-gray-600 dark:text-gray-300 text-sm"
            >
              {{ faq.answer }}
            </p>
          </transition>
        </div>
      </div>
    </section>
  </template>
  
  <script setup>
  import { ref } from 'vue'
  
  const faqs = [
    { question: 'What is your return policy?', answer: 'You can return any item within 30 days of purchase.' },
    { question: 'Do you offer international shipping?', answer: 'Yes, we ship to selected countries. Shipping fees may apply.' },
    { question: 'How can I track my order?', answer: 'Once your order is shipped, you will receive a tracking number via email.' },
    { question: 'Can I cancel or modify my order?', answer: 'Orders can be modified or canceled within 24 hours of placing them.' },
    { question: 'What payment methods do you accept?', answer: 'We accept Credit/Debit cards, PayPal, and Cash on Delivery for local orders.' },
  ]
  
  const activeIndex = ref(null)
  
  const toggle = (index) => {
    activeIndex.value = activeIndex.value === index ? null : index
  }
  </script>
  
  <style scoped>
  .accordion-enter-active, .accordion-leave-active {
    transition: all 0.3s ease;
  }
  .accordion-enter-from, .accordion-leave-to {
    max-height: 0;
    opacity: 0;
  }
  .accordion-enter-to, .accordion-leave-from {
    max-height: 500px;
    opacity: 1;
  }
  </style>
  