<script setup lang="ts">
import AppPhoto from '@/components/AppPhoto.vue'
import CopChart from '@/components/CopChart.vue'
import HeatPumpDrawing from '@/components/HeatPumpDrawing.vue'
import SectionHead from '@/components/SectionHead.vue'
import { de } from '@/composables/format'
import { products } from '@/data/products'
</script>

<template>
  <section id="produkte" aria-labelledby="produkte-titel" class="py-24 sm:py-32">
    <div class="container-page">
      <SectionHead number="01" label="Produkte" title-id="produkte-titel">
        <template #title>Vier Modelle, ein Kältemittel.</template>
        Drei Außengeräte, die Wärme aus der Luft holen, und eine Wärmepumpe, die sie aus dem Erdreich holt. Alle
        heizen, kühlen auf Wunsch und machen warmes Wasser bis 70&thinsp;°C.
      </SectionHead>

      <ul class="mt-16 grid border-t border-line sm:grid-cols-2 lg:grid-cols-4">
        <li
          v-for="(product, i) in products"
          :key="product.id"
          class="group relative flex flex-col border-b border-line py-8 sm:odd:pr-6 sm:even:border-l sm:even:pl-6 lg:pr-6 lg:[&:nth-child(n+2)]:border-l lg:[&:nth-child(n+2)]:pl-6 lg:last:pr-0"
          :style="{ '--accent': product.color }"
        >
          <span class="absolute inset-x-0 -top-px h-[3px] origin-left scale-x-0 bg-[var(--accent)] transition-transform duration-500 group-hover:scale-x-100" aria-hidden="true" />
          <p class="label flex justify-between text-steel">
            <span>{{ product.kind }}</span><span>{{ String(i + 1).padStart(2, '0') }}</span>
          </p>
          <div class="mt-6 flex h-36 items-end bg-cloud/60 px-6 py-5">
            <HeatPumpDrawing :drawing="product.drawing" class="h-full w-auto transition-transform duration-500 group-hover:-translate-y-1" />
          </div>
          <h3 class="mt-6 text-[1.85rem]">{{ product.name }}</h3>
          <p class="mt-2 mb-7 text-steel">{{ product.use }}</p>
          <dl class="mt-auto font-mono text-sm tabular-nums">
            <div class="flex justify-between border-t border-line py-2">
              <dt class="text-steel">Leistung</dt>
              <dd>{{ product.outputKw }} kW</dd>
            </div>
            <div class="flex justify-between border-t border-line py-2">
              <dt class="text-steel">SCOP</dt>
              <dd>{{ de(product.scop) }}</dd>
            </div>
            <div class="flex justify-between border-t border-line py-2">
              <dt class="text-steel">Schall</dt>
              <dd>{{ product.soundDb }} dB(A)</dd>
            </div>
            <div class="flex justify-between border-y border-line py-2">
              <dt class="text-steel">Kältemittel</dt>
              <dd class="flex items-center gap-2">
                <span class="size-2 rounded-full" :style="{ background: product.color }" aria-hidden="true" />{{ product.refrigerant }}
              </dd>
            </div>
          </dl>
        </li>
      </ul>
      <p class="mt-5 max-w-4xl text-sm text-steel">
        Leistung bei A2/W35 (Luft) bzw. B0/W35 (Sole); SCOP bei 35&thinsp;°C Vorlauf, durchschnittliches Klima;
        Schalldruck in 3&thinsp;m Abstand. Kältemittel bei allen: R290 (Propan).
      </p>

      <figure class="mt-24 grid gap-8 lg:grid-cols-12 lg:items-end">
        <div class="crop-marks lg:col-span-8">
          <AppPhoto
            name="test-lab"
            sizes="(min-width: 1344px) 820px, (min-width: 1024px) 62vw, 100vw"
            loading="lazy"
            class="aspect-[3/2] w-full object-cover"
          />
        </div>
        <figcaption class="lg:col-span-4">
          <p class="label text-steel">Abb. 2 — Klimakammer</p>
          <p class="mt-4 text-[clamp(1.5rem,2.4vw,2rem)] leading-[1.2] font-medium tracking-[-0.015em]">
            Jedes Gerät läuft vor der Auslieferung in der Klimakammer, bei −20 bis +35&thinsp;°C.
          </p>
          <p class="mt-4 text-steel">Was dabei herauskommt, zeigt das Diagramm: wie effizient jedes Modell bei Kälte bleibt.</p>
        </figcaption>
      </figure>

      <div class="mt-16">
        <CopChart />
      </div>
    </div>
  </section>
</template>
