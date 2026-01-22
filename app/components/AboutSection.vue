<template>
  <section class="max-w-7xl mx-auto px-6 py-16 hero-img-links">
    <h1 class="text-5xl font-bold text-highlighted text-center py-5">
      About Us
    </h1>
    <div class="text-lg sm:text-xl/8 text-muted text-pretty py-5 text-center ">
      <p>
        Heike and Anna support you in navigating professional change with confidence, clarity, and agency. We combine deep expertise in career and systemic coaching with hands-on practical tools and proven methods.
      </p>
      <p>
        We support you at critical transition points – whether you are entering a new role, changing careers, or adapting to technology-driven work environments. Our work is driven by the belief that sustainable career growth emerges where personal development, technical competence, and practical relevance intersect.
      </p>
    </div>
    <div class="relative grid gap-8 grid-cols-1 sm:grid-cols-2 lg:grid-cols-2">
      <UPageCard
        :ui="{
          root: `
      border-0
      ring-0
      focus:ring-0
      focus-visible:ring-0
      hover:ring-0
      hover:border-0
      active:ring-0
      backdrop-blur-md
      shadow-lg
      transition
    `
        }"
        class="border-0 bg-[#fff3e3] text-center mx-auto
  backdrop-blur-md
  shadow-lg
  transition
  hover:shadow-xl
"
      >
        <div class="flex flex-col items-center text-center gap-4 p-6">
          <img
            src="/images/images/heike.jpg"
            alt="Heike Rödel"
            class="w-40 h-40 rounded-full object-cover"
            width="270"
            height="270"
          >

          <h3 class="text-xl font-semibold text-highlighted">
           Heike Rödel
          </h3>

          <p class="text-balance text-base text-muted">
           Heike Rödel is an experienced career and job coach based in Berlin, specializing in supporting international professionals with their next career steps. With a strong background in recruitment and HR, she uses creative and evidence-based methods to guide clients in today’s changing job market. Her coaching is shaped by hands-on experience, a deep understanding of career transitions, and a passion for helping people unlock their potential.
          </p>
        </div>
      </UPageCard>
      
      <UPageCard
        :ui="{
          root: `
      border-0
      ring-0
      focus:ring-0
      focus-visible:ring-0
      hover:ring-0
      hover:border-0
      active:ring-0
      backdrop-blur-md
      shadow-lg
      transition
    `
        }"
        class="border-0 bg-[#fff3e3] text-center mx-auto
  backdrop-blur-md
  shadow-lg
  transition
  hover:shadow-xl
"
      >
        <div class="flex flex-col items-center text-center gap-4 p-6">
          <img
            src="/images/images/anna.jpg"
            alt="Anna Lebert-Wietholtz"
            class="w-40 h-40 rounded-full object-cover"
            width="270"
            height="270"
          >

          <h3 class="text-xl font-semibold text-highlighted">
           Anna Lebert-Wietholtz
          </h3>

          <p class="text-balance text-base text-muted">
          Anna is a Berlin-based tech trainer and certified systemic coach who enables adults to work confidently with modern technologies. With a background in full-stack development and extensive experience in adult education, she turns complex topics into clear and practical learning experiences. She focuses on training and coaching people moving into tech-driven roles and helps people build confidence, strengthen problem-solving skills, and navigate professional change with resilience.
          </p>
        </div>
      </UPageCard>
    </div>
  </section>
</template>
