<template>
  <nav class="nav hidden lg:block">
    <ul class="mt-7 grid w-full max-w-[28rem] grid-cols-2 gap-2 pt-1 xl:mt-8">
      <li v-for="section in ['about', 'projects', 'services', 'experience']" :key="section">
        <a class="group flex min-h-11 items-center gap-4 rounded-lg px-4 py-2 glass-nav glass-nav-hover" :href="'#' + section">
          <span class="nav-indicator h-1.5 w-5 shrink-0 rounded-full"></span>
          <span class="nav-text text-sm font-semibold text-neutral-200">{{ t('nav.' + section) }}</span>
        </a>
      </li>
    </ul>
  </nav>
</template>

<script setup>
import { useI18n } from 'vue-i18n'

const { t } = useI18n()
</script>
