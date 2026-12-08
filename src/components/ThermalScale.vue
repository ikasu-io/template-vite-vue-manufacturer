<script setup lang="ts">
// Das Temperaturband im Kopf: was eine Wärmepumpe macht, auf einer Skala von
// −20 bis +70 °C. Aus kalter Außenluft wird Heizwasser und Warmwasser.
import { de } from '@/composables/format'
import { copAt, products } from '@/data/products'

const min = -20
const max = 70
const at = (t: number) => `${((t - min) / (max - min)) * 100}%`

/** Die drei Punkte auf dem Band. `outdoor` ist die Außentemperatur, für die gerechnet wird. */
const outdoor = -7
const marks = [
  { temp: outdoor, label: 'Außenluft' },
  { temp: 35, label: 'Heizung' },
  { temp: 70, label: 'Warmwasser' },
]
const ticks = Array.from({ length: (max - min) / 10 + 1 }, (_, i) => min + i * 10)

const smallest = products[0]!
const cop = de(Math.round(copAt(smallest, outdoor) * 10) / 10)
const t = (n: number) => (n < 0 ? `−${-n}` : `${n}`)
</script>

<template>
  <figure class="thermal">
    <div class="relative h-14">
      <div
        v-for="(mark, i) in marks"
        :key="mark.temp"
        class="absolute bottom-0 flex flex-col"
        :class="i === marks.length - 1 ? '-translate-x-full items-end text-right' : i === 0 ? '' : 'max-sm:-translate-x-full max-sm:items-end max-sm:text-right'"
        :style="{ left: at(mark.temp) }"
      >
        <span class="font-mono text-[1.35rem] leading-none tabular-nums sm:text-2xl">{{ t(mark.temp) }}&thinsp;°C</span>
        <span class="label mt-1 text-steel">{{ mark.label }}</span>
      </div>
    </div>
    <div class="relative mt-2.5 h-2.5">
      <div class="bar bg-thermal absolute inset-0" />
      <span
        v-for="mark in marks"
        :key="mark.temp"
        class="absolute -top-2.5 h-[calc(100%+0.625rem)] w-px bg-graphite"
        :style="{ left: at(mark.temp) }"
      />
    </div>
    <div class="relative mt-1.5 h-4 font-mono text-[11px] text-steel" aria-hidden="true">
      <span
        v-for="tick in ticks"
        :key="tick"
        class="absolute top-0 -translate-x-1/2 first:translate-x-0 last:-translate-x-full"
        :class="tick % 20 === 0 || tick === max ? '' : 'max-sm:hidden'"
        :style="{ left: at(tick) }"
      >{{ t(tick) }}</span>
    </div>
    <figcaption class="mt-4 max-w-md text-sm text-steel">
      Bei {{ t(outdoor) }}&thinsp;°C draußen macht der {{ smallest.name }} aus einer Kilowattstunde Strom
      {{ cop }} Kilowattstunden Wärme.
    </figcaption>
  </figure>
</template>

<style scoped>
.bar {
  transform-origin: left;
  animation: fill 1.6s 0.3s cubic-bezier(0.65, 0, 0.35, 1) both;
}
@keyframes fill {
  from {
    transform: scaleX(0);
  }
}
</style>
