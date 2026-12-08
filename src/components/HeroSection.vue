<script setup lang="ts">
// Kopfbereich: Überschrift und Temperaturband links, rechts das Gerät im
// Garten mit seinen Daten. Das Foto bewegt sich beim Scrollen etwas
// langsamer als die Seite (Parallaxe), bei „Bewegung reduzieren“ nicht.
import { ref } from 'vue'

import AppPhoto from '@/components/AppPhoto.vue'
import ThermalScale from '@/components/ThermalScale.vue'
import { de } from '@/composables/format'
import { useScrollProgress } from '@/composables/useScrollProgress'
import { company } from '@/data/company'
import { products } from '@/data/products'

const hero = ref<HTMLElement | null>(null)
useScrollProgress(hero)

// Das Gerät auf dem Foto: das Außengerät mit zwei Lüftern.
const shown = products.find((p) => p.id === 'luftwerk-12')!
const bestScop = de(Math.max(...products.map((p) => p.scop)))

const facts = [
  { value: `bis ${bestScop}`, label: 'Jahresarbeitszahl' },
  { value: 'R290', label: 'Kältemittel Propan' },
  { value: '20 Jahre', label: 'Ersatzteile je Gerät' },
  { value: `seit ${company.founded}`, label: `Familienbetrieb in ${company.town}` },
]
</script>

<template>
  <section id="top" ref="hero" class="relative overflow-hidden pt-16" style="--progress: 0.5">
    <div class="blueprint pointer-events-none absolute inset-x-0 top-0 h-[85%]" aria-hidden="true" />
    <div class="container-page relative grid gap-x-10 gap-y-12 pt-10 pb-14 sm:pt-14 lg:grid-cols-12 lg:pt-16 lg:pb-20">
      <div class="flex flex-col lg:col-span-7">
        <p class="label flex flex-wrap gap-x-3 text-steel">
          <span class="text-graphite">Wärmepumpen</span><span aria-hidden="true">/</span><span>Werk {{ company.town }}</span
          ><span aria-hidden="true">/</span><span>Schwäbische Alb</span>
        </p>
        <h1 class="mt-7 text-[clamp(2.6rem,5.3vw,4.6rem)] leading-[1.07]">
          Wärme aus der Luft.<br />
          <span class="text-steel">Gebaut auf der Schwäbischen&nbsp;Alb.</span>
        </h1>
        <p class="mt-7 max-w-xl text-lg text-steel">
          Wir entwickeln, bauen und prüfen Wärmepumpen für Häuser, Mehrfamilienhäuser und Betriebe, alle mit dem
          natürlichen Kältemittel R290 und alle in unserem Werk in {{ company.town }}.
        </p>
        <div class="mt-8 flex flex-wrap gap-3">
          <a
            href="#produkte"
            class="group inline-flex h-12 items-center gap-3 bg-heat-dark px-6 font-medium text-white transition-colors hover:bg-graphite"
          >
            Modelle vergleichen
            <span class="transition-transform group-hover:translate-x-1" aria-hidden="true">→</span>
          </a>
          <a
            href="#kontakt"
            class="inline-flex h-12 items-center border border-graphite/40 px-6 font-medium transition-colors hover:border-graphite hover:bg-graphite hover:text-white"
          >
            Installateur finden
          </a>
        </div>
        <ThermalScale class="mt-14 lg:mt-auto lg:pt-14" />
      </div>

      <figure class="lg:col-span-5">
        <div class="crop-marks">
          <div class="relative aspect-[4/5] overflow-hidden bg-cloud">
            <AppPhoto
              name="heat-pump-house"
              sizes="(min-width: 1344px) 520px, (min-width: 1024px) 38vw, 100vw"
              fetchpriority="high"
              class="photo absolute inset-0 size-full object-cover"
            />
            <!-- Hinweislinie vom Gerät zu seinen Daten -->
            <span class="absolute top-[56%] left-[38%] size-3 -translate-1/2 rounded-full border-2 border-white bg-heat" aria-hidden="true" />
            <span class="absolute top-[56%] right-4 left-[38%] h-px bg-white" aria-hidden="true" />
            <div class="absolute top-[56%] right-4 w-[min(12.5rem,50%)] -translate-y-1/2 bg-paper/95 p-3.5 text-graphite backdrop-blur">
              <p class="label text-steel">{{ shown.kind }}</p>
              <p class="mt-1 text-lg font-medium">{{ shown.name }}</p>
              <dl class="mt-2 flex justify-between gap-2 border-t border-line pt-2 font-mono text-[11px] tabular-nums">
                <div><dt class="sr-only">Leistung</dt><dd>{{ shown.outputKw }} kW</dd></div>
                <div><dt class="sr-only">SCOP</dt><dd>{{ de(shown.scop) }}</dd></div>
                <div><dt class="sr-only">Schall</dt><dd>{{ shown.soundDb }} dB</dd></div>
              </dl>
            </div>
          </div>
        </div>
        <figcaption class="label mt-4 flex justify-between gap-4 text-steel">
          <span>Abb. 1 — {{ shown.name }} im Garten</span><span>{{ company.town }}</span>
        </figcaption>
      </figure>
    </div>

    <ul class="container-page relative grid grid-cols-2 lg:grid-cols-4">
      <li
        v-for="(fact, i) in facts"
        :key="fact.label"
        class="border-t border-graphite py-5 pr-4"
        :class="[i % 2 ? 'border-l border-l-line pl-4 lg:pl-5' : 'pl-0', i === 2 ? 'lg:border-l lg:border-l-line lg:pl-5' : '']"
      >
        <p class="text-2xl font-medium tabular-nums sm:text-[1.75rem]">{{ fact.value }}</p>
        <p class="label mt-1.5 text-steel">{{ fact.label }}</p>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.photo {
  transform: translate3d(0, calc((var(--progress) - 0.5) * 140px), 0) scale(1.2);
  will-change: transform;
}
</style>
