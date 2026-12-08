<script setup lang="ts">
import { ref } from 'vue'

import AppPhoto from '@/components/AppPhoto.vue'
import SectionHead from '@/components/SectionHead.vue'
import { useScrollProgress } from '@/composables/useScrollProgress'
import { company } from '@/data/company'
import { history } from '@/data/history'

// Das Werksfoto unten bewegt sich beim Scrollen etwas gegen die Seite.
const plant = ref<HTMLElement | null>(null)
useScrollProgress(plant)
</script>

<template>
  <section id="unternehmen" aria-labelledby="unternehmen-titel" class="py-24 sm:py-32">
    <div class="container-page">
      <SectionHead number="03" label="Unternehmen" title-id="unternehmen-titel">
        <template #title>Ein Familienbetrieb, seit {{ company.founded }}.</template>
        Aus einem Heizungsbaubetrieb mit zwei Gesellen ist ein Hersteller geworden. Geblieben ist die Nähe zu den
        Handwerksbetrieben, die unsere Geräte einbauen: Viele kennen wir seit Jahrzehnten.
      </SectionHead>

      <div class="mt-16 grid gap-x-10 gap-y-12 lg:grid-cols-12">
        <figure class="lg:col-span-5">
          <div class="crop-marks lg:sticky lg:top-24">
            <AppPhoto name="assembly" sizes="(min-width: 1344px) 520px, (min-width: 1024px) 38vw, 100vw" loading="lazy" class="aspect-[4/5] w-full object-cover" />
          </div>
        </figure>
        <ol class="lg:col-span-7">
          <li
            v-for="item in history"
            :key="item.year"
            class="group grid gap-x-8 gap-y-2 border-t border-line py-7 first:border-graphite last:border-b sm:grid-cols-[9rem_1fr]"
          >
            <p class="text-[2.6rem] leading-none font-light tracking-[-0.02em] tabular-nums text-steel transition-colors group-hover:text-heat-dark">
              {{ item.year }}
            </p>
            <div>
              <h3 class="text-[1.45rem]">{{ item.title }}</h3>
              <p class="mt-2 max-w-lg text-steel">{{ item.text }}</p>
            </div>
          </li>
        </ol>
      </div>
    </div>

    <figure ref="plant" class="container-page mt-24" style="--progress: 0.5">
      <div class="relative aspect-[4/3] overflow-hidden bg-cloud sm:aspect-[21/9]">
        <AppPhoto name="plant" sizes="(min-width: 1344px) 1264px, 100vw" loading="lazy" class="plant absolute inset-0 size-full object-cover" />
      </div>
      <figcaption class="label mt-4 flex flex-wrap justify-between gap-x-6 gap-y-1 text-steel">
        <span>Abb. 5 — Das Werk am Rand von {{ company.town }}</span>
        <span>Holzbau · Solardach 1,9 MWp · Prüfstand · Ausbildungswerkstatt</span>
      </figcaption>
    </figure>
  </section>
</template>

<style scoped>
.plant {
  transform: translate3d(0, calc((var(--progress) - 0.5) * -120px), 0) scale(1.18);
}
</style>
