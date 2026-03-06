<template>
  <section class="min-h-screen flex items-center bg-safety-light px-6 py-24 md:py-32">
    <div class="max-w-4xl mx-auto w-full grid md:grid-cols-2 gap-12 md:gap-8 items-center">
      
      <!-- Text Content -->
      <div class="space-y-8 flex flex-col justify-center text-center md:text-left">
        <div class="space-y-4">
          <h1 class="text-4xl md:text-5xl lg:text-6xl font-bold tracking-tight text-safety-dark">
            Help is one tap away.
          </h1>
          <p class="text-lg md:text-xl text-safety-gray max-w-lg mx-auto md:mx-0 leading-relaxed">
            Send your location, alert trusted contacts, and record evidence instantly.
          </p>
        </div>
        
        <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
          <button class="bg-safety-red text-white px-8 py-4 rounded-xl font-semibold text-lg hover:bg-red-600 transition-all duration-300 ease-in-out hover:scale-[1.02] hover:shadow-[0_0_20px_rgba(229,57,53,0.4)] focus:outline-none focus:ring-4 focus:ring-red-900">
            Get the app
          </button>
          <button class="bg-transparent text-white border border-neutral-700 px-8 py-4 rounded-xl font-semibold text-lg hover:bg-neutral-900 hover:border-neutral-500 transition-all duration-300 ease-in-out hover:scale-[1.02] focus:outline-none focus:ring-4 focus:ring-neutral-800">
            How it works
          </button>
        </div>
      </div>

      <!-- Visual Representation -->
      <div class="flex justify-center md:justify-end">
        <div class="relative w-64 h-64 md:w-80 md:h-80 bg-safety-white rounded-full flex items-center justify-center shadow-lg border border-neutral-800">
          <div class="absolute inset-4 bg-red-950/30 rounded-full flex items-center justify-center">
            <button class="w-32 h-32 md:w-40 md:h-40 bg-safety-red text-safety-white rounded-full flex items-center justify-center text-3xl md:text-4xl font-bold tracking-widest shadow-md hover:scale-110 transition-all duration-500 ease-in-out">
              SOS
            </button>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
// Hero section for the Safety App
</script>
