<template>
    <section class="py-16 bg-gray-50 dark:bg-gray-950">
      <div class="max-w-7xl mx-auto px-4 md:px-6">
        <h2 class="text-3xl font-bold text-gray-900 dark:text-white mb-8 text-center">Shop by Category</h2>
        <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-6">
          <CategoryCard
            v-for="(category, index) in categories"
            :key="index"
            :name="category.name"
            :image="category.image"
          />
        </div>
      </div>
    </section>
  </template>
  
  <script setup>
  import CategoryCard from './CategoryCard.vue'
  
  const categories = [
  { name: 'Electronics', image: 'https://images.unsplash.com/photo-1550009158-9ebf69173e03?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NHx8ZWxlY3Ryb25pY3N8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&q=60&w=500' },
  { name: 'Fashion', image: 'https://images.unsplash.com/photo-1483985988355-763728e1935b?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8M3x8ZmFzaGlvbnxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&q=60&w=500' },
  { name: 'Beauty', image: 'https://plus.unsplash.com/premium_photo-1684407616442-8d5a1b7c978e?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MXx8YmVhdXR5fGVufDB8fDB8fHww&auto=format&fit=crop&q=60&w=500' },
  { name: 'Home & Kitchen', image: 'https://images.unsplash.com/photo-1556911220-e15b29be8c8f?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8aG9tZSUyMGFuZCUyMGtpdGNoZW58ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&q=60&w=500' },
  { name: 'Sports', image: 'https://plus.unsplash.com/premium_photo-1684820878202-52781d8e0ea9?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NXx8c3BvcnRzfGVufDB8fDB8fHww&auto=format&fit=crop&q=60&w=500' },
  { name: 'Toys', image: 'https://images.unsplash.com/photo-1596461404969-9ae70f2830c1?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8dG95c3xlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&q=60&w=500' },
  { name: 'Books', image: 'https://images.unsplash.com/photo-1495446815901-a7297e633e8d?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NHx8Ym9va3N8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&q=60&w=500' },
  { name: 'Automotive', image: 'https://images.unsplash.com/photo-1567789884554-0b844b597180?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8YXV0b21vdGl2ZXxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&q=60&w=500' },
  { name: 'Grocery', image: 'https://images.unsplash.com/photo-1542838132-92c53300491e?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8Z3JvY2VyeXxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&q=60&w=500' },
  { name: 'Health', image: 'https://plus.unsplash.com/premium_photo-1675808577247-2281dc17147a?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8OXx8aGVhbHRofGVufDB8fDB8fHww&auto=format&fit=crop&q=60&w=500' },
]
  </script>
  