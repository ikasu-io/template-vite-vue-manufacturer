<script setup lang="ts">
import { ref } from 'vue'

import SectionHead from '@/components/SectionHead.vue'
import { de } from '@/composables/format'
import { useInView } from '@/composables/useInView'

// Treibhauspotenzial (GWP, 100 Jahre) je Kilogramm Kältemittel, im Vergleich.
const refrigerants = [
  { name: 'R410A', note: 'bis 2019 in Wärmepumpen üblich', gwp: 2088 },
  { name: 'R32', note: 'in vielen Geräten heute', gwp: 675 },
  { name: 'R290', note: 'Propan, in allen unseren Geräten', gwp: 3, ours: true },
]
const most = Math.max(...refrigerants.map((r) => r.gwp))

const points = [
  {
    title: 'Propan statt F-Gase',
    text: 'R290 hat ein Treibhauspotenzial von 3. Die bis 2019 üblichen Kältemittel lagen bei über 2.000.',
  },
  {
    title: 'Strom vom eigenen Dach',
    text: 'Die Solaranlage auf der Montagehalle liefert 1,9 MW Spitzenleistung, über das Jahr gut die Hälfte unseres Stroms.',
  },
  {
    title: 'Reparieren statt tauschen',
    text: 'Für jedes Gerät halten wir zwanzig Jahre lang Ersatzteile bereit. Lüfter, Platinen und Pumpen lassen sich einzeln wechseln.',
  },
]

const chart = ref<HTMLElement | null>(null)
const drawn = useInView(chart)
</script>

<template>
  <section id="nachhaltigkeit" aria-labelledby="nachhaltigkeit-titel" class="bg-cloud py-24 sm:py-32">
    <div class="container-page">
      <SectionHead number="04" label="Nachhaltigkeit" title-id="nachhaltigkeit-titel">
        <template #title>Eine Wärmepumpe ist nur so gut <span class="text-meadow-dark">wie ihr Bau.</span></template>
      </SectionHead>

      <figure ref="chart" class="mt-16 grid gap-x-10 gap-y-8 lg:grid-cols-12" :data-drawn="drawn">
        <figcaption class="lg:col-span-3">
          <p class="label text-steel">Abb. 6 — Kältemittel</p>
          <p class="mt-3 text-steel">Treibhauspotenzial je Kilogramm, verglichen mit CO₂ (= 1), über 100 Jahre.</p>
        </figcaption>
        <ul class="lg:col-span-9">
          <li
            v-for="(r, i) in refrigerants"
            :key="r.name"
            class="grid items-center gap-x-6 gap-y-2 border-t border-graphite/25 py-5 last:border-b sm:grid-cols-[14rem_1fr_6rem]"
          >
            <p>
              <span class="block text-xl font-medium" :class="r.ours ? 'text-meadow-dark' : ''">{{ r.name }}</span>
              <span class="label text-steel">{{ r.note }}</span>
            </p>
            <div class="h-3 bg-graphite/[0.07]">
              <div
                class="bar h-full"
                :class="r.ours ? 'bg-meadow-dark' : 'bg-graphite'"
                :style="{ width: `max(${(r.gwp / most) * 100}%, 4px)`, transitionDelay: `${i * 150}ms` }"
              />
            </div>
            <p
              class="text-[2rem] leading-none font-light tracking-[-0.02em] tabular-nums sm:text-right"
              :class="r.ours ? 'text-meadow-dark' : ''"
            >
              {{ de(r.gwp) }}
            </p>
          </li>
        </ul>
      </figure>

      <ol class="mt-20 grid gap-10 md:grid-cols-3 md:gap-8">
        <li v-for="(point, i) in points" :key="point.title" class="border-t border-graphite pt-5">
          <p class="label text-steel">{{ String(i + 1).padStart(2, '0') }}</p>
          <h3 class="mt-4 text-[1.6rem]">{{ point.title }}</h3>
          <p class="mt-3 text-steel">{{ point.text }}</p>
        </li>
      </ol>
    </div>
  </section>
</template>

<style scoped>
.bar {
  transform-origin: left;
  transform: scaleX(0);
  transition: transform 1.2s cubic-bezier(0.22, 1, 0.36, 1);
}
[data-drawn='true'] .bar {
  transform: none;
}
@media (prefers-reduced-motion: reduce) {
  .bar {
    transform: none;
  }
}
</style>
