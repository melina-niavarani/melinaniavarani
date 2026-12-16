<template>
  <section id="contact" class="w-full py-10 md:py-16" :aria-label="t('contact.ariaLabel')">
    <div class="mx-auto max-w-7xl px-6 md:px-12 lg:px-24">
      <div class="cta-panel">
        <div class="max-w-3xl">
          <h2 class="text-3xl font-black tracking-tight text-neutral-50 md:text-5xl">
            {{ t('contact.title') }}
          </h2>
          <p class="mt-5 text-base leading-8 text-neutral-300 md:text-lg">
            {{ t('contact.description') }}
          </p>
        </div>

        <div class="mt-8 flex w-full flex-col gap-3 sm:flex-row lg:mt-0 lg:w-auto lg:min-w-[22rem] lg:flex-col xl:flex-row">
          <a
            class="contact-primary-button"
            href="https://www.linkedin.com/in/melinaniavarani"
            target="_blank"
            rel="noreferrer"
          >
            {{ t('contact.primary') }}
          </a>
          <a
            class="contact-email-button"
            :href="emailHref"
          >
            {{ t('contact.secondary') }}
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

const emailSubject = 'Project inquiry from melinaniavarani.com'
const emailHref = computed(() => `mailto:m.niavarani@hotmail.com?subject=${encodeURIComponent(emailSubject)}&body=${encodeURIComponent(t('contact.emailBody'))}`)
</script>
