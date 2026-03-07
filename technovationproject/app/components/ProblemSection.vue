<template>
  <section ref="sectionRef" class="py-24 bg-safety-light px-6 overflow-hidden">
    <div class="max-w-4xl mx-auto md:flex gap-16 items-center">
      
      <div class="animate-fade opacity-0 md:w-1/2 mb-12 md:mb-0 space-y-6">
        <h2 class="text-3xl md:text-4xl font-bold text-safety-dark">Why this matters.</h2>
        <p class="text-lg text-safety-gray leading-relaxed">
          Safety should not be complicated. A fast way to get help when you need it most is essential.
        </p>
      </div>
      
      <div class="md:w-1/2">
        <ul class="space-y-8">
          <li class="animate-fade opacity-0 flex items-start gap-4">
            <div class="mt-1 w-2 h-2 rounded-full bg-safety-red flex-shrink-0"></div>
            <p class="text-safety-dark font-medium text-lg leading-snug">
              Emergencies happen unexpectedly, leaving no time to unlock a phone or dial numbers.
            </p>
          </li>
          <li class="animate-fade opacity-0 flex items-start gap-4">
            <div class="mt-1 w-2 h-2 rounded-full bg-safety-red flex-shrink-0"></div>
            <p class="text-safety-dark font-medium text-lg leading-snug">
              Calling emergency services alone isn't always enough — loved ones need to know too.
            </p>
          </li>
          <li class="animate-fade opacity-0 flex items-start gap-4">
            <div class="mt-1 w-2 h-2 rounded-full bg-safety-red flex-shrink-0"></div>
            <p class="text-safety-dark font-medium text-lg leading-snug">
              Fast alerts drastically increase overall safety and reduce response times.
            </p>
          </li>
          <li class="animate-fade opacity-0 flex items-start gap-4">
            <div class="mt-1 w-2 h-2 rounded-full bg-safety-red flex-shrink-0"></div>
            <p class="text-safety-dark font-medium text-lg leading-snug">
              Share your location instantly to get help faster when every second counts.
            </p>
          </li>
        </ul>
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
        start: "top 80%",
      }
    }
  )
})
</script>
