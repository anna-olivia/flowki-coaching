<script setup lang="ts">

const questions: {  quote: string, answer: string }[] = [
  {
      
    quote:
      'Are you currently looking for a new job and feeling overwhelmed by today’s job market?',
      answer: 
      'You will learn practical strategies to deal with uncertainty, AI-driven changes, and the challenges of finding a new job',
   
   
  },

   {
    quote:
      'Do you want to reorient yourself but aren’t quite sure which jobs or professions would be a good fit for you?',
        answer: 
      'You will leave with a personal action plan, clear next steps, and concrete ideas for applications and networking'
  },
   {
    quote:
      'Do you want to learn more about yourself and discover the resources and strenghts you can always rely on?',
        answer: 
      'You will identify your strengths, resources and talents that you can always rely on and You will reflect on your current career situation and which perspectives you see for your professional future'
  },
 {
    quote:
      'Do you want to learn more about yourself and discover the resources and strenghts you can always rely on?',
        answer: 
      'You will identify your strengths, resources and talents that you can always rely on and You will reflect on your current career situation and which perspectives you see for your professional future'
  },
 {
    quote:
      'Do you want to learn more about yourself and discover the resources and strenghts you can always rely on?',
        answer: 
      'You will identify your strengths, resources and talents that you can always rely on and You will reflect on your current career situation and which perspectives you see for your professional future'
  },
 {
    quote:
      'Do you want to learn more about yourself and discover the resources and strenghts you can always rely on?',
        answer: 
      'You will identify your strengths, resources and talents that you can always rely on and You will reflect on your current career situation and which perspectives you see for your professional future'
  },]
 
</script>

<template>
      <section class="max-w-7xl mx-auto px-6 py-16">
 
    <h1 class="text-5xl sm:text-7xl text-pretty tracking-tight font-bold text-highlighted mb-5 text-center">
      FlowKi - Workshop</h1> 
       <div class="text-lg sm:text-xl/8 text-muted text-pretty py-5 text-center">
      <p>  In the FlowKi Workshop you gain clarity about your next career step in Berlin’s and Germany’s international job market. You work on your strengths, your story, and concrete strategies to move forward.
</p>

</div>

   <UPageColumns>
    <UPageCard
      variant="solid"
      icon="i-lucide-feather"
      title="Are you currently looking for a new job and feeling overwhelmed by today’s job market?"
      description="In our FlowKi Workshop you will reflect on your current career situation and which perspectives you see for your professional future
"
      :ui="{ leadingIcon: 'size-6' }"
    />

    <UPageCard
      v-for="(question, index) in questions"
      :key="index"
      variant="subtle"
       icon="i-lucide-feather"
      :title="question.quote"
      :description="question.answer"
     
    >
    </UPageCard>
  </UPageColumns>
 


  </section>
</template>
