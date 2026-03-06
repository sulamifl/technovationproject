<template>
  <main class="font-sans text-safety-dark bg-safety-white min-h-screen selection:bg-red-100 selection:text-safety-dark">
    <HeroSection />
    <FeaturesSection />
    <ProblemSection />
    <TrustSection />
    <CTASection />
  </main>
</template>

<script setup>
import HeroSection from '~/components/HeroSection.vue'
import FeaturesSection from '~/components/FeaturesSection.vue'
import ProblemSection from '~/components/ProblemSection.vue'
import TrustSection from '~/components/TrustSection.vue'
import CTASection from '~/components/CTASection.vue'

useHead({
  title: 'SOS App | Help is one tap away',
  meta: [
    { name: 'description', content: 'A fast way to get help when you need it most. Personal safety and emergency app designed for Kazakhstan.' }
  ],
  htmlAttrs: {
    lang: 'en'
  }
})
</script>
