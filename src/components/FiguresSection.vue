<script setup lang="ts">
import FiguresChart from '@/components/FiguresChart.vue'
import SectionHead from '@/components/SectionHead.vue'
import { de } from '@/composables/format'
import { people, totals } from '@/data/figures'

const figures = [
  { value: de(totals.units), unit: '', label: 'Wärmepumpen gebaut seit 2008' },
  { value: de(people.employees), unit: '', label: 'Beschäftigte in Ebersgrund' },
  { value: de(people.apprentices), unit: '', label: 'Auszubildende' },
  { value: String(people.localParts), unit: '%', label: 'der Teile aus weniger als 200 km' },
]
</script>

<template>
  <section id="kennzahlen" aria-labelledby="kennzahlen-titel" class="dark-panel bg-graphite py-24 text-white sm:py-32">
    <div class="container-page">
      <SectionHead number="02" label="Kennzahlen" title-id="kennzahlen-titel" dark>
        <template #title>In Zahlen, Stand Ende {{ totals.lastYear }}.</template>
      </SectionHead>
      <dl class="mt-16 grid grid-cols-2 lg:grid-cols-4">
        <div
          v-for="(figure, i) in figures"
          :key="figure.label"
          class="flex flex-col-reverse justify-end border-t border-white/20 py-6 pr-4"
          :class="[i % 2 ? 'border-l pl-4 sm:pl-6' : '', i === 2 ? 'lg:border-l lg:pl-6' : '']"
        >
          <dt class="label mt-3 text-white/70">{{ figure.label }}</dt>
          <dd class="text-[clamp(2.6rem,5.4vw,4.75rem)] leading-none font-light tracking-[-0.02em] tabular-nums">
            {{ figure.value }}<span v-if="figure.unit" class="ml-1 text-heat">{{ figure.unit }}</span>
          </dd>
        </div>
      </dl>

      <div class="mt-20 grid gap-x-10 gap-y-8 lg:grid-cols-12">
        <div class="lg:col-span-3">
          <p class="label text-white/70">Abb. 4 — Jahr für Jahr</p>
          <h3 class="mt-3 text-[1.85rem]">Gebaut und eingespart</h3>
          <p class="mt-3 text-white/75">
            Gebaute Geräte je Jahr und das CO₂, das alle laufenden Geräte zusammen gegenüber einer Gasheizung
            eingespart haben: rund {{ de(Math.round(totals.co2 / 1000) * 1000) }} Tonnen.
          </p>
        </div>
        <div class="min-w-0 lg:col-span-9">
          <FiguresChart />
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* Das Diagramm ist für hellen Grund gezeichnet; hier bekommt es helle Linien und Beschriftungen. */
.dark-panel {
  --color-line: rgb(255 255 255 / 0.14);
  --color-steel: rgb(255 255 255 / 0.68);
}
</style>
