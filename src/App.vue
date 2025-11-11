<template>
  <!-- Navbar -->
  <Navbar
    :brand="'Ecom'"
    :logo="'/favicon.ico'"
    :links="navLinks"
    :icons="navIcons"
    :fixed="true"
  />

  <!-- Main content -->
  <main class="pt-20 min-h-screen bg-white dark:bg-gray-950 transition-colors duration-300">
    
    <!-- Hero Section -->
    <Hero />

    <!-- Brand Strip Section -->
    <BrandStrip />

    <!-- Categories Section -->
    <Category />

    <!-- Example: Product Listings Section (can be added later) -->
    <ProductListing />

    <!-- Example: Newsletter Section (can be added later) -->
    <Newsletter />

    <FAQs />

  </main>

  <!-- Footer & Back to Top -->
  <Footer :brand="'Ecom'" />
  <BackToTop />
</template>

<script setup>
import Navbar from './components/common/navbar/Navbar.vue'
import Footer from './components/common/Footer.vue'
import BackToTop from './components/common/BackToTop.vue'

// Sections
import Hero from './components/Hero.vue'
import BrandStrip from './components/BrandStrip.vue'
import Category from './components/Category.vue'
import ProductListing from './components/ProductListing.vue'
import Newsletter from './components/Newsletter.vue'
import FAQs from './components/FAQs.vue'

// ✅ Define your navigation links with sublinks
const navLinks = [
  { label: 'Home', href: '/' },
  {
    label: 'Shop',
    href: '/shop',
    sublinks: [
      { label: 'All Products', href: '/shop' },
      { label: 'Sale', href: '/sale' },
    ],
  },
  { label: 'About', href: '/about' },
  { label: 'Contact', href: '/contact' },
]

// ✅ Define icons visibility
const navIcons = {
  search: true,
  wishlist: true,
  cart: true,
  themeToggle: true,
}
</script>

<style>
html {
  scroll-behavior: smooth;
}
</style>
