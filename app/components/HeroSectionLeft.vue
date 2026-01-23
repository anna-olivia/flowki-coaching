<script setup lang="ts">
import { defineNuxtLink } from 'nuxt/app';

</script>

<template>
<UPageSection class="border-2 border-fuchsia-500">  
     <template #header>
          <h1>FlowKi Career Coaching</h1>
     </template> 
     
      <template #body >
      <img src="/images/hero/hero-img.jpg" alt="your Coaches" class="border-2 border-amber-200">
      <div class="border-amber-500 border-2 my-6 p-5">
<p> Feeling stuck between job security and freedom, or overwhelmed by job search options? Discover your personalized career roadmap through coaching today.</p>
<div class="flex justify-around gap-4 mt-4">
<button class="w-full py-3 rounded hover:opacity-90 transition cursor-pointer bg-[#2d4358] text-amber-50"
      >
        Get your FlowKi Career Path
      </button>
 <button class="w-full py-3 rounded hover:opacity-90 transition cursor-pointer bg-[#2d4358] text-amber-50"
      >
        Get your FlowKi Career Path
      </button>
 
</div>
      </div> 
      </template>
 </UPageSection>
 </template>