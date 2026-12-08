<script setup lang="ts">
// Die Fußzeile als Schriftfeld, wie unten rechts auf einer technischen Zeichnung.
import SiteLogo from '@/components/SiteLogo.vue'
import { company } from '@/data/company'
</script>

<template>
  <footer class="bg-graphite pt-20 pb-10 text-white">
    <div class="container-page">
      <div class="bg-thermal h-1.5" aria-hidden="true" />
      <div class="grid border-x border-b border-white/20 text-sm sm:grid-cols-2 lg:grid-cols-12">
        <div class="cell lg:col-span-4">
          <p class="cell-label">Hersteller</p>
          <SiteLogo class="mt-4 [&_.logo-sub]:text-white/70" />
        </div>
        <div class="cell sm:border-l lg:col-span-3">
          <p class="cell-label">Anschrift</p>
          <p class="mt-3 text-white/85">
            {{ company.name }}<br />{{ company.street }}<br />{{ company.postcode }} {{ company.town }}
          </p>
        </div>
        <div class="cell lg:col-span-3 lg:border-l">
          <p class="cell-label">Kontakt</p>
          <a :href="`mailto:${company.email}`" class="mt-3 inline-block break-all text-white/85 underline decoration-white/30 underline-offset-4 hover:decoration-white">
            {{ company.email }}
          </a>
        </div>
        <nav class="cell sm:border-l lg:col-span-2" aria-label="Rechtliches">
          <p class="cell-label">Rechtliches</p>
          <ul class="mt-3 space-y-1">
            <li><RouterLink to="/impressum/" class="text-white/85 hover:text-white hover:underline">Impressum</RouterLink></li>
            <li><RouterLink to="/datenschutz/" class="text-white/85 hover:text-white hover:underline">Datenschutz</RouterLink></li>
          </ul>
        </nav>
        <div class="cell sm:col-span-2 lg:col-span-10">
          <p class="cell-label">Hinweis</p>
          <p class="mt-3 max-w-3xl text-white/75">
            {{ company.name }} ist ein erfundenes Unternehmen: Ort, Personen, Produkte und Zahlen sind ausgedacht.
            Diese Website, ihre Texte und Bilder wurden mit KI erstellt und werden mit
            <a href="https://ikasu.io" class="text-white underline underline-offset-4">Ikasu</a> gepflegt.
          </p>
        </div>
        <div class="cell sm:col-span-2 lg:col-span-2 lg:border-l">
          <p class="cell-label">Blatt</p>
          <p class="mt-3 font-mono text-white/85">EG-01 · Rev. {{ new Date().getFullYear() }}</p>
        </div>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.cell {
  border-color: rgb(255 255 255 / 0.2);
  border-top-width: 1px;
  padding: 1rem 1.25rem 1.5rem;
}
.cell-label {
  font-family: var(--font-mono);
  font-size: 0.6875rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: rgb(255 255 255 / 0.6);
}
</style>
