<template>
  <section ref="sectionRef" class="py-24 bg-safety-white px-6 overflow-hidden">
    <div class="max-w-4xl mx-auto">
      
      <div class="animate-fade opacity-0 text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-safety-dark mb-4">How it works</h2>
        <p class="text-lg text-safety-gray max-w-2xl mx-auto">
          Designed for speed when every second counts. Reliable protection that's always ready.
        </p>
      </div>

      <div class="grid md:grid-cols-2 gap-x-12 gap-y-16">
        
        <!-- Feature 1 -->
        <div class="animate-fade opacity-0 flex flex-col sm:flex-row gap-6 items-start">
          <div class="flex-shrink-0 w-12 h-12 rounded-xl bg-red-950/30 flex items-center justify-center text-safety-red">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
            </svg>
          </div>
          <div>
            <h3 class="text-xl font-bold text-safety-dark mb-2">Instant SOS alert</h3>
            <p class="text-safety-gray leading-relaxed">
              Press the SOS button to instantly notify all your trusted contacts that you need immediate assistance.
            </p>
          </div>
        </div>

        <!-- Feature 2 -->
        <div class="animate-fade opacity-0 flex flex-col sm:flex-row gap-6 items-start">
          <div class="flex-shrink-0 w-12 h-12 rounded-xl bg-red-950/30 flex items-center justify-center text-safety-red">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11a7 7 0 01-7 7m0 0a7 7 0 01-7-7m7 7v4m0 0H8m4 0h4m-4-8a3 3 0 01-3-3V5a3 3 0 116 0v6a3 3 0 01-3 3z"></path>
            </svg>
          </div>
          <div>
            <h3 class="text-xl font-bold text-safety-dark mb-2">Voice activation</h3>
            <p class="text-safety-gray leading-relaxed">
              Trigger emergency mode entirely hands-free using your pre-configured voice command.
            </p>
          </div>
        </div>

        <!-- Feature 3 -->
        <div class="animate-fade opacity-0 flex flex-col sm:flex-row gap-6 items-start">
          <div class="flex-shrink-0 w-12 h-12 rounded-xl bg-red-950/30 flex items-center justify-center text-safety-red">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
            </svg>
          </div>
          <div>
            <h3 class="text-xl font-bold text-safety-dark mb-2">Live location sharing</h3>
            <p class="text-safety-gray leading-relaxed">
              Automatically share your precise real-time location with your trusted contacts as soon as SOS is triggered.
            </p>
          </div>
        </div>

        <!-- Feature 4 -->
        <div class="animate-fade opacity-0 flex flex-col sm:flex-row gap-6 items-start">
          <div class="flex-shrink-0 w-12 h-12 rounded-xl bg-red-950/30 flex items-center justify-center text-safety-red">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"></path>
            </svg>
          </div>
          <div>
            <h3 class="text-xl font-bold text-safety-dark mb-2">Evidence recording</h3>
            <p class="text-safety-gray leading-relaxed">
              Upon activation, audio and video recording starts automatically and syncs securely to the cloud.
            </p>
          </div>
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
        start: "top 80%",
      }
    }
  )
})
</script>
