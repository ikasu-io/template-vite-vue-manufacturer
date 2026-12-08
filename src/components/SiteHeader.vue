<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'
import { Menu, X } from '@lucide/vue'

import SiteLogo from '@/components/SiteLogo.vue'

const links = [
  { hash: '#produkte', label: 'Produkte' },
  { hash: '#kennzahlen', label: 'Kennzahlen' },
  { hash: '#unternehmen', label: 'Unternehmen' },
  { hash: '#karriere', label: 'Karriere' },
  { hash: '#kontakt', label: 'Kontakt' },
]

const open = ref(false)
const scrolled = ref(false)
const onScroll = () => (scrolled.value = window.scrollY > 16)
onMounted(() => {
  onScroll()
  window.addEventListener('scroll', onScroll, { passive: true })
})
onBeforeUnmount(() => window.removeEventListener('scroll', onScroll))
</script>

<template>
  <header
    class="fixed inset-x-0 top-0 z-40 border-b transition-colors duration-300"
    :class="scrolled || open ? 'border-line bg-paper/90 backdrop-blur-md' : 'border-transparent bg-transparent'"
  >
    <nav class="container-page flex h-16 items-center justify-between gap-6" aria-label="Hauptnavigation">
      <RouterLink to="/" aria-label="Ebersgrund Wärmetechnik, Startseite">
        <SiteLogo />
      </RouterLink>
      <ul class="hidden items-center gap-8 text-[15px] md:flex">
        <li v-for="link in links" :key="link.hash">
          <RouterLink :to="{ path: '/', hash: link.hash }" class="nav-link">
            {{ link.label }}
          </RouterLink>
        </li>
      </ul>
      <RouterLink
        :to="{ path: '/', hash: '#kontakt' }"
        class="hidden h-10 items-center gap-2 bg-graphite px-4 text-sm font-medium text-white transition-colors hover:bg-heat-dark lg:inline-flex"
      >
        Installateur finden
      </RouterLink>
      <button
        type="button"
        class="-mr-2 p-2 md:hidden"
        :aria-expanded="open"
        aria-controls="mobile-menu"
        @click="open = !open"
      >
        <X v-if="open" class="size-6" aria-hidden="true" />
        <Menu v-else class="size-6" aria-hidden="true" />
        <span class="sr-only">{{ open ? 'Menü schließen' : 'Menü öffnen' }}</span>
      </button>
    </nav>
    <ul v-if="open" id="mobile-menu" class="container-page border-t border-line pt-2 pb-6 md:hidden">
      <li v-for="(link, i) in links" :key="link.hash" class="border-b border-line">
        <RouterLink :to="{ path: '/', hash: link.hash }" class="flex items-baseline gap-4 py-3.5 text-2xl" @click="open = false">
          <span class="label text-steel">0{{ i + 1 }}</span>{{ link.label }}
        </RouterLink>
      </li>
    </ul>
  </header>
</template>

<style scoped>
.nav-link {
  background: linear-gradient(currentColor, currentColor) no-repeat 0 100% / 0 1px;
  padding-block: 4px;
  transition: background-size 0.3s ease;
}
.nav-link:hover {
  background-size: 100% 1px;
}
</style>
