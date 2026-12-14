<template>
  <section
    id="about"
    class="mb-20 scroll-mt-16 md:mb-32 lg:mb-48 lg:scroll-mt-24"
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

      <p v-if="te('about.video')" class="text-lg leading-8 text-neutral-200">{{ t('about.video') }}</p>

      <div class="grid gap-3 sm:grid-cols-3">
        <div
          v-for="signal in tm('about.signals')"
          :key="signal.value"
          class="rounded-lg border border-white/10 bg-neutral-950/35 p-4"
        >
          <p class="text-2xl font-black text-neutral-50">{{ signal.value }}</p>
          <p class="mt-1 text-xs font-medium leading-5 text-neutral-400">{{ signal.label }}</p>
        </div>
      </div>

      <div class="tools-panel animate-slide-up" style="animation-delay: 0.4s;">
        <p class="mb-6 text-lg font-semibold gradient-text">{{ t('about.toolsTitle') }}</p>
        <ul class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <li
            v-for="(tool, index) in tm('about.tools')"
            :key="index"
            class="flex items-center text-base text-neutral-300 hover:text-primary-300 transition-all duration-200 group hover:translate-x-1"
          >
            <span class="w-2.5 h-2.5 bg-gradient-to-r from-primary-400 to-accent-400 rounded-full ms-3 me-3 flex-shrink-0 group-hover:scale-125 transition-transform"></span>
            {{ tool }}
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>

<script setup>
import { useI18n } from 'vue-i18n'

const { t, tm, te } = useI18n()
</script>
