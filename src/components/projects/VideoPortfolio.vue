<script setup>
import { useI18n } from 'vue-i18n'

const { t, locale } = useI18n()
const drive = 'https://drive.google.com/file/d/'
const films = [
  {
    id: 'inside-the-process',
    driveId: '1K1TaEe8Twc-Yug1HowMvL8RhKLXQHJVA',
  },
  {
    id: 'bitumen',
    driveId: '1jBd-UdQSNHGluhItzdPINMsyzmTZ-Prd',
  },
  {
    id: 'cargo-miniature',
    driveId: '1k-DChp-od5CoCEmryUYcwXIawbf4oAar',
  },
]

</script>

<template>
  <section id="video-portfolio" aria-labelledby="video-title"
    class="mx-auto max-w-7xl py-12 md:px-12 lg:px-24">
    <p class="text-sm font-bold text-accent-200">{{ t('videos.eyebrow') }}</p>
    <div class="mt-3 mb-6 flex flex-wrap items-center justify-between gap-4">
      <h2 id="video-title" class="text-3xl font-black md:text-5xl">{{ t('videos.title') }}</h2>
      <a href="https://drive.google.com/drive/folders/1zoVYj1FvACAvrVm3MbBa9udty0HIxpBi?usp=drive_link"
        target="_blank" rel="noreferrer" class="section-link-button">{{ t('videos.all') }}</a>
    </div>
    <article v-for="(film, index) in films" :id="film.id" :key="film.id"
      class="scroll-mt-6 grid items-center gap-5 border-t border-white/15 py-8 lg:grid-cols-[2fr_3fr] lg:gap-10 target:border-accent-200">
      <div>
        <p class="text-sm font-semibold text-primary-200">
          {{ (index + 1).toLocaleString(locale, { minimumIntegerDigits: 2 }) }} / {{ t(`videos.${film.id}.format`) }}
        </p>
        <h3 class="mt-2 text-2xl font-bold">
          <a :href="'#' + film.id" class="hover:underline underline-offset-4">{{ t(`videos.${film.id}.title`) }}</a>
        </h3>
        <p v-if="locale !== 'fa'" class="mt-4 text-sm leading-6 text-neutral-200">
          <strong class="block text-accent-200">{{ t('videos.role') }}</strong>
          {{ t('videos.credit') }}
        </p>
        <a :href="drive + film.driveId + '/view'" target="_blank" rel="noreferrer" class="mt-5 inline-block text-primary-200 underline underline-offset-4">
          {{ t('videos.open') }}<span class="sr-only"> {{ t(`videos.${film.id}.title`) }}</span>
        </a>
      </div>
      <iframe :src="drive + film.driveId + '/preview'" :title="t(`videos.${film.id}.title`)" loading="lazy"
        class="aspect-video w-full rounded-lg bg-black" allow="fullscreen; picture-in-picture" allowfullscreen />
    </article>
  </section>
</template>
