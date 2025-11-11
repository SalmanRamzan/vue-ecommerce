<template>
    <section class="max-w-7xl mx-auto px-4 md:px-6 py-10">
      <h2 class="text-2xl font-bold text-gray-900 dark:text-white mb-6">Featured Products</h2>
      <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
        <ProductCard
          v-for="product in products"
          :key="product.id"
          :product="product"
        />
      </div>
    </section>
  </template>
  
  <script setup>
  import ProductCard from './ProductCard.vue'
  
  const products = [
  {
    id: 1,
    name: 'Wireless Headphones',
    description: 'High-quality over-ear wireless headphones with noise cancellation.',
    image: 'https://images.unsplash.com/photo-1517336714731-489689fd1ca8?auto=format&fit=crop&w=400&q=80',
    originalPrice: 5000,
    discountPrice: 3750,
    reviews: 120,
    rating: 4,
  },
  {
    id: 2,
    name: 'Smart Watch',
    description: 'Stay connected and track your fitness with this stylish smartwatch.',
    image: 'https://images.unsplash.com/photo-1516574187841-cb9cc2ca948b?auto=format&fit=crop&w=400&q=80',
    originalPrice: 8000,
    discountPrice: 6000,
    reviews: 85,
    rating: 5,
  },
  {
    id: 3,
    name: 'DSLR Camera',
    description: 'Capture stunning photos and videos with this professional DSLR camera.',
    image: 'https://images.unsplash.com/photo-1625545013865-80da35181abf?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8ZHNscnxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&q=60&w=500',
    originalPrice: 45000,
    discountPrice: 40000,
    reviews: 32,
    rating: 4,
  },
  {
    id: 4,
    name: 'Gaming Laptop',
    description: 'High-performance gaming laptop for the ultimate gaming experience.',
    image: 'https://images.unsplash.com/photo-1640955014216-75201056c829?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8Z2FtaW5nJTIwbGFwdG9wfGVufDB8fDB8fHww&auto=format&fit=crop&q=60&w=500',
    originalPrice: 120000,
    discountPrice: 108000,
    reviews: 65,
    rating: 5,
  },
  {
    id: 5,
    name: 'Bluetooth Speaker',
    description: 'Portable speaker with crystal-clear sound and deep bass.',
    image: 'https://images.unsplash.com/photo-1582978571763-2d039e56f0c3?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Nnx8Ymx1ZXRvb3RoJTIwc3BlYWtlcnxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&q=60&w=500',
    originalPrice: 3500,
    discountPrice: 2800,
    reviews: 54,
    rating: 4,
  },
  {
    id: 6,
    name: 'Laptop Backpack',
    description: 'Durable and stylish backpack with padded laptop compartment.',
    image: 'https://images.unsplash.com/photo-1667411424598-96b5e5f3139b?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8OHx8bGFwdG9wJTIwYmFja3BhY2t8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&q=60&w=500',
    originalPrice: 2000,
    discountPrice: 1500,
    reviews: 40,
    rating: 4,
  },
  {
    id: 7,
    name: 'Fitness Tracker',
    description: 'Monitor your health and activity with this sleek tracker.',
    image: 'https://plus.unsplash.com/premium_photo-1681433383783-661b519b154a?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MXx8Zml0bmVzcyUyMHRyYWNrZXJ8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&q=60&w=500',
    originalPrice: 4500,
    discountPrice: 3600,
    reviews: 70,
    rating: 5,
  },
  {
    id: 8,
    name: 'Digital Camera',
    description: 'Compact digital camera with excellent image quality.',
    image: 'https://images.unsplash.com/photo-1698502453332-03fa2ddceb71?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NHx8ZGlnaXRhbCUyMGNhbWVyYXxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&q=60&w=500',
    originalPrice: 22000,
    discountPrice: 19800,
    reviews: 30,
    rating: 4,
  },
  {
    id: 9,
    name: 'Wireless Mouse',
    description: 'Ergonomic wireless mouse with adjustable DPI.',
    image: 'https://images.unsplash.com/photo-1660491083562-d91a64d6ea9c?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8d2lyZWxlc3MlMjBtb3VzZXxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&q=60&w=500',
    originalPrice: 1200,
    discountPrice: 900,
    reviews: 55,
    rating: 4,
  },
  {
    id: 10,
    name: 'Mechanical Keyboard',
    description: 'RGB backlit mechanical keyboard with tactile switches.',
    image: 'https://images.unsplash.com/photo-1558050032-160f36233a07?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NHx8bWVjaGFuaWNhbCUyMGtleWJvYXJkfGVufDB8fDB8fHww&auto=format&fit=crop&q=60&w=500',
    originalPrice: 4000,
    discountPrice: 3200,
    reviews: 48,
    rating: 5,
  },
  {
    id: 11,
    name: 'Smartphone',
    description: 'Latest model smartphone with high-end camera and display.',
    image: 'https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=400&q=80',
    originalPrice: 90000,
    discountPrice: 85000,
    reviews: 95,
    rating: 5,
  },
  {
    id: 12,
    name: 'Tablet',
    description: 'Lightweight tablet with high-resolution display.',
    image: 'https://images.unsplash.com/photo-1623126908029-58cb08a2b272?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NHx8dGFibGV0fGVufDB8fDB8fHww&auto=format&fit=crop&q=60&w=500',
    originalPrice: 25000,
    discountPrice: 22000,
    reviews: 60,
    rating: 4,
  },
  {
    id: 13,
    name: 'Action Camera',
    description: 'Waterproof action camera for outdoor adventures.',
    image: 'https://images.unsplash.com/photo-1685615359827-aa31d97578e7?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8N3x8YWN0aW9uJTIwY2FtZXJhfGVufDB8fDB8fHww&auto=format&fit=crop&q=60&w=500',
    originalPrice: 15000,
    discountPrice: 12500,
    reviews: 38,
    rating: 4,
  },
  {
    id: 14,
    name: 'Drone',
    description: 'High-performance drone with 4K camera.',
    image: 'https://plus.unsplash.com/premium_photo-1714618849685-89cad85746b1?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MXx8ZHJvbmV8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&q=60&w=500',
    originalPrice: 60000,
    discountPrice: 55000,
    reviews: 22,
    rating: 5,
  },
  {
    id: 15,
    name: 'Portable Charger',
    description: 'High-capacity power bank for all your devices.',
    image: 'https://plus.unsplash.com/premium_photo-1679423807759-afb3c145c535?ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NXx8cG9ydGFiYWxlJTIwY2hhcmdlcnxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&q=60&w=500',
    originalPrice: 2500,
    discountPrice: 2000,
    reviews: 65,
    rating: 4,
  },
]

  </script>
  