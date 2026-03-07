<template>
  <section ref="sectionRef" class="py-24 bg-[#050505] px-6 border-t border-neutral-900 relative overflow-hidden">
    <div class="max-w-3xl mx-auto text-center space-y-8 mb-16">
      
      <h2 class="animate-fade opacity-0 text-4xl md:text-5xl font-bold text-white tracking-tight">
        Stay safe wherever you go.
      </h2>
      
      <p class="animate-fade opacity-0 text-xl text-safety-gray max-w-xl mx-auto">
        Be part of a safer future. Join thousands of people across Kazakhstan who prioritize their peace of mind every single day.
      </p>

      <div class="animate-fade opacity-0 pt-4">
        <button class="bg-safety-red text-white px-10 py-5 rounded-xl font-bold text-xl hover:bg-red-600 transition-all duration-300 ease-in-out hover:scale-[1.02] hover:shadow-[0_0_20px_rgba(229,57,53,0.4)] focus:outline-none focus:ring-4 focus:ring-red-900 shadow-sm w-full sm:w-auto">
          Get started
        </button>
      </div>
    </div>
    
    <div class="animate-fade opacity-0 max-w-4xl mx-auto border-t border-neutral-800/50 pt-8 mt-12 text-center">
      <p class="text-neutral-500 text-sm">
        &copy; 2026 SOS App Kazakhstan. All rights reserved.
      </p>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

const sectionRef = ref(null)

onMounted(() => {
  gsap.registerPlugin(ScrollTrigger)
  const elements = sectionRef.value.querySelectorAll('.animate-fade')
  gsap.fromTo(elements, 
    { opacity: 0, y: 40 },
    {
      opacity: 1,
      y: 0,
      duration: 0.8,
      stagger: 0.15,
      ease: "power2.out",
      scrollTrigger: {
        trigger: sectionRef.value,
        start: "top 85%",
      }
    }
  )
})
</script>
