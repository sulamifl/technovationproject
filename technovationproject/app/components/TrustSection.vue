<template>
  <section ref="sectionRef" class="py-24 bg-safety-light px-6 border-b border-t border-neutral-800 overflow-hidden">
    <div class="max-w-4xl mx-auto text-center">
      <h2 class="animate-fade opacity-0 text-3xl font-bold text-safety-dark mb-12">Built on Trust & Safety</h2>
      
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-8 text-left">
        
        <div class="animate-fade opacity-0 space-y-3">
          <div class="text-safety-dark font-semibold text-lg border-l-2 border-safety-red pl-3">
            Full Privacy
          </div>
          <p class="text-safety-gray text-sm pl-3 leading-relaxed">
            Your data is encrypted end-to-end. We never sell or share your personal information.
          </p>
        </div>

        <div class="animate-fade opacity-0 space-y-3">
          <div class="text-safety-dark font-semibold text-lg border-l-2 border-safety-red pl-3">
            Protected Alerts
          </div>
          <p class="text-safety-gray text-sm pl-3 leading-relaxed">
            All emergency messages and audio recordings are transmitted through secure channels.
          </p>
        </div>

        <div class="animate-fade opacity-0 space-y-3">
          <div class="text-safety-dark font-semibold text-lg border-l-2 border-safety-red pl-3">
            You Decide
          </div>
          <p class="text-safety-gray text-sm pl-3 leading-relaxed">
            You have total control. Sharing only starts when you choose to activate an alert.
          </p>
        </div>

        <div class="animate-fade opacity-0 space-y-3">
          <div class="text-safety-dark font-semibold text-lg border-l-2 border-safety-red pl-3">
            Verified Trust
          </div>
          <p class="text-safety-gray text-sm pl-3 leading-relaxed">
            Alerts go only to the emergency contacts you have personally selected and verified.
          </p>
        </div>
        
      </div>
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
