<template>
  <section
    id="about"
    class="scroll-mt-16 lg:scroll-mt-24"
    :aria-label="t('about.ariaLabel')"
  >
    <div
      class="sticky top-0 z-20 -mx-6 mb-6 w-screen glass-card px-6 py-5 md:-mx-12 md:px-12 lg:sr-only lg:relative lg:top-auto lg:mx-auto lg:w-full lg:px-0 lg:py-0 lg:opacity-0"
    >
      <h2 class="text-sm font-bold uppercase tracking-widest gradient-text lg:sr-only">
        {{ t('about.title') }}
      </h2>
    </div>

    <div class="glass-card p-6 md:p-10 lg:p-12 space-y-8 animate-fade-in">
      <div class="space-y-6">
        <p class="text-lg md:text-xl leading-relaxed text-neutral-200 animate-slide-up" style="animation-delay: 0.1s;">{{ t('about.p1') }}</p>
        <p class="text-lg md:text-xl leading-relaxed text-neutral-200 animate-slide-up" style="animation-delay: 0.2s;">{{ t('about.p2') }}</p>
        <p class="text-lg md:text-xl leading-relaxed text-neutral-200 animate-slide-up" style="animation-delay: 0.3s;">{{ t('about.p3') }}</p>
      </div>

    </div>
  </section>
</template>

<script setup>
import { useI18n } from 'vue-i18n'

const { t } = useI18n()
</script>
