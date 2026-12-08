<script setup lang="ts">
import AppPhoto from '@/components/AppPhoto.vue'
import SectionHead from '@/components/SectionHead.vue'
import { company } from '@/data/company'
import { apprenticeships, jobs } from '@/data/jobs'

const mailto = (subject: string) => `mailto:${company.emails.jobs}?subject=${encodeURIComponent(`Bewerbung: ${subject}`)}`
</script>

<template>
  <section id="karriere" aria-labelledby="karriere-titel" class="py-24 sm:py-32">
    <div class="container-page">
      <SectionHead number="05" label="Karriere" title-id="karriere-titel">
        <template #title>Arbeiten in {{ company.town }}.</template>
        Feste Arbeitszeiten, Tarif der Metall- und Elektroindustrie, eine Kantine mit Essen aus der Region und ein
        Werk, das man mit dem Rad erreicht. Bewerben Sie sich formlos per E-Mail.
      </SectionHead>

      <div class="mt-16 grid gap-x-10 gap-y-16 lg:grid-cols-12">
        <div class="lg:col-span-7 lg:col-start-6 lg:row-start-1">
          <h3 class="label flex justify-between border-b border-graphite pb-3 text-steel">
            <span>Offene Stellen</span><span>{{ String(jobs.length).padStart(2, '0') }}</span>
          </h3>
          <ul>
            <li v-for="job in jobs" :key="job.title" class="border-b border-line">
              <a :href="mailto(job.title)" class="job group grid gap-x-6 gap-y-3 py-7 sm:grid-cols-[1fr_auto]">
                <div>
                  <p class="label text-steel">{{ job.team }}</p>
                  <h4 class="mt-2 text-[1.5rem] transition-colors group-hover:text-heat-dark">{{ job.title }}</h4>
                  <p class="mt-2 max-w-xl text-steel">{{ job.text }}</p>
                  <p class="mt-4 flex flex-wrap gap-x-5 gap-y-1 font-mono text-xs text-steel">
                    <span>{{ job.location }}</span><span>{{ job.type }}</span><span>{{ job.start }}</span>
                  </p>
                </div>
                <span
                  class="inline-flex h-10 items-center gap-2 self-start justify-self-start border border-graphite/40 px-4 text-sm font-medium transition-colors group-hover:border-graphite group-hover:bg-graphite group-hover:text-white"
                >
                  Bewerben <span aria-hidden="true">→</span>
                </span>
              </a>
            </li>
          </ul>
        </div>

        <aside class="lg:col-span-5 lg:col-start-1 lg:row-start-1" aria-labelledby="ausbildung-titel">
          <div class="crop-marks">
            <AppPhoto name="apprentices" sizes="(min-width: 1344px) 520px, (min-width: 1024px) 38vw, 100vw" loading="lazy" class="aspect-[3/2] w-full object-cover" />
          </div>
          <div class="mt-8 border-t border-graphite pt-5">
            <p class="label text-steel">Ausbildung</p>
            <h3 id="ausbildung-titel" class="mt-3 text-[1.85rem]">Beginn jedes Jahr am 1.&nbsp;August</h3>
            <ul class="mt-5">
              <li
                v-for="(name, i) in apprenticeships"
                :key="name"
                class="flex gap-4 border-t border-line py-3"
              >
                <span class="label pt-1 text-steel">{{ String.fromCharCode(65 + i) }}</span>{{ name }}
              </li>
            </ul>
            <a
              :href="mailto('Ausbildung')"
              class="mt-6 inline-flex h-12 items-center gap-3 bg-heat-dark px-6 font-medium text-white transition-colors hover:bg-graphite"
            >
              Für eine Ausbildung bewerben <span aria-hidden="true">→</span>
            </a>
          </div>
        </aside>
      </div>
    </div>
  </section>
</template>
