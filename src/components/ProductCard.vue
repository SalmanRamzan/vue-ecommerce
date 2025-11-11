<template>
    <div class="bg-white dark:bg-gray-800 rounded-lg shadow hover:shadow-lg transition p-2 flex flex-col">
      <!-- Product Image with Discount Badge -->
      <div class="relative">
        <img :src="product.image" :alt="product.name" class="w-full h-48 object-cover rounded-lg" />
        <div v-if="discountPercentage" class="absolute top-2 right-2 bg-red-500 text-white text-xs font-bold px-2 py-1 rounded">
          {{ discountPercentage }}% OFF
        </div>
      </div>
  
      <!-- Product Info -->
      <div class="mt-3 flex flex-col flex-1">
        <h3 class="text-gray-900 dark:text-white font-semibold text-lg truncate">{{ product.name }}</h3>
        <p class="text-gray-600 dark:text-gray-300 text-sm mt-1 line-clamp-2">{{ product.description }}</p>
  
        <!-- Price & Ratings -->
        <div class="flex items-center justify-between mt-2">
          <div class="flex items-baseline gap-2">
            <span class="text-gray-900 dark:text-white font-bold text-lg">₹{{ product.discountPrice }}</span>
            <span v-if="discountPercentage" class="line-through text-gray-400 text-sm">₹{{ product.originalPrice }}</span>
          </div>
          <div class="flex items-center gap-1">
            <span class="text-sm text-gray-500 dark:text-gray-300">({{ product.reviews }})</span>
            <div class="flex items-center">
              <template v-for="star in 5" :key="star">
                <svg v-if="star <= product.rating" xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-yellow-400" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M12 .587l3.668 7.431 8.2 1.193-5.934 5.776 1.4 8.167L12 18.897l-7.334 3.857 1.4-8.167-5.934-5.776 8.2-1.193z"/>
                </svg>
                <svg v-else xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-gray-300 dark:text-gray-600" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M12 .587l3.668 7.431 8.2 1.193-5.934 5.776 1.4 8.167L12 18.897l-7.334 3.857 1.4-8.167-5.934-5.776 8.2-1.193z"/>
                </svg>
              </template>
            </div>
          </div>
        </div>
  
        <!-- Action Buttons -->
        <div class="mt-3 flex gap-1 text-sm">
          <button class="flex-1 flex items-center justify-center gap-1 bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2 px-4 rounded transition">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13l-1.5 6H19m-9 0a1 1 0 100 2 1 1 0 000-2m8 0a1 1 0 100 2 1 1 0 000-2"/>
            </svg>
            Add to Cart
          </button>
  
          <button class="flex-1 flex items-center justify-center gap-1 bg-green-600 hover:bg-green-700 text-white font-semibold py-2 px-4 rounded transition">
            <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M5 12h14M12 5l7 7-7 7"/>
            </svg>
            Buy Now
          </button>
        </div>
      </div>
    </div>
  </template>
  
  <script setup>
  import { computed } from 'vue'
  
  const props = defineProps({
    product: { type: Object, required: true },
  })
  
  const discountPercentage = computed(() => {
    if (props.product.originalPrice && props.product.discountPrice) {
      return Math.round(((props.product.originalPrice - props.product.discountPrice) / props.product.originalPrice) * 100)
    }
    return null
  })
  </script>
  
  <style scoped>
  .line-clamp-2 {
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
  </style>
  