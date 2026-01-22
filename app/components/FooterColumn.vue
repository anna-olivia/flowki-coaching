<script setup lang="ts">
import type { FooterColumn } from '@nuxt/ui'

const currentYear = new Date().getFullYear()
const columns: FooterColumn[] = [

  {
    label: 'Articles & Tools',
    children: [
      {
        label: 'The flower of your needs',
        to: '/flowertool',
        target: '_blank'
      },
      {
        label: 'The systemic approach',
        to: '/blog#systemic'

      },
      {
        label: 'Karriereanker',
        to: '/blog#anker'
      }
    ]
  },
  {
    label: 'Social Media',
    children: [
      {
        label: 'The FlowKi Channel',
        to: 'https://www.youtube.com/',
        target: '_blank'
      },
      {
        label: 'LinkedIn',
        to: 'https://www.linkedin.com/',
        target: '_blank'
      },
      {
        label: 'FlowKi Insta',
        to: 'https://www.instagram.com/',
        target: '_blank'
      }
    ]
  },
  {
    label: `Flowki - Career Coaching • © ${currentYear}`,
    children: [
      {
        label: 'Contact',
        to: '/contact'

      },
      {
        label: 'Impressum',
        to: '/impressum'

      },
      {
        label: 'Privacy',
        to: '/datenschutz'
      }
    ]
  }
]
</script>

<template>
  <UFooterColumns :columns="columns">
    <template #right>
      <form
        name="email"
        method="POST"
        action="/success"
        data-netlify="true"
        netlify-honeypot="bot-field"
      >
        <!-- Netlify Pflichtfeld -->
        <input
          type="hidden"
          name="form-name"
          value="email"
        >
        <!-- Honeypot -->
        <p class="hidden">
          <label>
            Don’t fill this out:
            <input name="bot-field">
          </label>
        </p>
        <UFormField
          name="email"
          label="Subscribe to our newsletter"
          size="lg"
        >
          <UInput
            type="email"
            class="w-full py-4"
            name="email"
            required
            placeholder="you@example.com"
          >
            <template #trailing>
              <UButton
                type="submit"
                size="xs"
                color="neutral"
                label="Subscribe"
                class="cursor-pointer"
              />
            </template>
          </UInput>
        </UFormField>
      </form>
    </template>
  </UFooterColumns>
</template>
