<template>
  <section class="max-w-7xl mx-auto px-6 py-16 hero-img-small bg-top-right">
    <h1 class="text-5xl font-bold text-highlighted text-center py-5">
      FlowKi Career Coaching
    </h1>
    <UPageSection
      id="coaching"
      title="What You'll gain from FlowKi Career Coaching "
      description="Our FlowKi Process combines job coaching and career counseling to help you question limiting beliefs, strengthen your self-awareness, and make confident decisions about your professional future. You experience a dynamic, supportive, international group where reflection, experimentation, and honest exchange foster both personal and professional growth."
      :ui="{
        root: `py-0`, container: `px-6 sm:py-4 lg:py-4`, title: `lg:text-3xl`

      }"
      :features="[{
        icon: 'i-lucide-paperclip',
        title: 'Intercultural Collaboration & Team Skills',
        description: 'Connect with diverse professionals, master teambuilding, and build the collaboration skills to thrive in multicultural, international work environments.'
      }, {
        icon: 'i-lucide-paperclip',
        title: 'Career Clarity & Job Search Strategies',
        description: 'Get personalized coaching to discover your strengths, develop concrete job search strategies, and create a clear action plan for the changing job market.'
      }, {
        icon: 'i-lucide-paperclip',
        title: 'Emotional Agility & Growth Mindset',
        description: 'Transform feedback into growth, embrace challenges, and build resilience to navigate AI-driven changes, career transitions, and uncertainty with confidence.',
        ui: {
          root: 'self-center'
        }
      }]"
    />
  </section>
</template>
