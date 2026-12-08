<script setup lang="ts">
import AppPhoto from '@/components/AppPhoto.vue'
import SectionHead from '@/components/SectionHead.vue'
import { company } from '@/data/company'

const ways = [
  {
    title: 'Für Hausbesitzer',
    text: 'Wir verkaufen über das Fachhandwerk. Schreiben Sie uns Ihre Postleitzahl, und wir nennen Ihnen Partnerbetriebe in Ihrer Nähe.',
    email: company.emails.homeowners,
    action: 'Installateur finden',
  },
  {
    title: 'Für Installateure',
    text: 'Schulungen im Werk, Planungshilfe und ein Kundendienst, der zurückruft. Werden Sie Partnerbetrieb.',
    email: company.emails.installers,
    action: 'Partner werden',
  },
  {
    title: 'Für die Presse',
    text: 'Fotos, Zahlen und Gesprächspartner aus Geschäftsführung und Entwicklung.',
    email: company.emails.press,
    action: 'Presseanfrage',
  },
]
</script>

<template>
  <section id="kontakt" aria-labelledby="kontakt-titel" class="border-t border-line bg-paper py-24 sm:py-32">
    <div class="container-page">
      <SectionHead number="06" label="Kontakt" title-id="kontakt-titel">
        <template #title>Wer eine Wärmepumpe sucht, findet hier den&nbsp;Weg.</template>
      </SectionHead>

      <div class="mt-16 grid gap-x-10 gap-y-12 lg:grid-cols-12">
        <address class="not-italic lg:col-span-5">
          <p class="label text-steel">Werk und Verwaltung</p>
          <p class="mt-4 text-[clamp(1.6rem,2.6vw,2.2rem)] leading-[1.2] font-medium tracking-[-0.015em]">
            {{ company.street }}<br />
            {{ company.postcode }} {{ company.town }}<br />
            <span class="text-steel">{{ company.region }}</span>
          </p>
          <a
            :href="`mailto:${company.email}`"
            class="mt-6 inline-block font-mono text-sm underline decoration-line underline-offset-6 transition-colors hover:decoration-heat-dark"
          >
            {{ company.email }}
          </a>
        </address>
        <div class="grid grid-cols-2 gap-4 lg:col-span-6 lg:col-start-7">
          <AppPhoto name="heat-pump-house" decorative sizes="(min-width: 1024px) 290px, 50vw" loading="lazy" class="aspect-[4/5] w-full object-cover" />
          <AppPhoto name="installer-hands" sizes="(min-width: 1024px) 290px, 50vw" loading="lazy" class="aspect-[4/5] w-full object-cover" />
        </div>
      </div>

      <ul class="mt-20 grid md:grid-cols-3">
        <li
          v-for="(way, i) in ways"
          :key="way.title"
          class="flex flex-col border-t border-graphite py-7 md:pr-8 md:[&:nth-child(n+2)]:border-l md:[&:nth-child(n+2)]:border-l-line md:[&:nth-child(n+2)]:pl-8"
        >
          <p class="label text-steel">{{ String.fromCharCode(65 + i) }}</p>
          <h3 class="mt-4 text-[1.6rem]">{{ way.title }}</h3>
          <p class="mt-3 mb-8 text-steel">{{ way.text }}</p>
          <a
            :href="`mailto:${way.email}?subject=${encodeURIComponent(way.action)}`"
            class="group mt-auto inline-flex h-12 items-center justify-between gap-3 px-5 font-medium transition-colors"
            :class="i === 0 ? 'bg-heat-dark text-white hover:bg-graphite' : 'border border-graphite/40 hover:border-graphite hover:bg-graphite hover:text-white'"
          >
            {{ way.action }} <span class="transition-transform group-hover:translate-x-1" aria-hidden="true">→</span>
          </a>
        </li>
      </ul>
    </div>
  </section>
</template>
