<script setup lang="ts">
defineProps<{ title: string }>()
</script>

<template>
  <article class="container-page pt-32 pb-28 sm:pt-40">
    <header class="grid gap-x-8 gap-y-5 border-t border-graphite pt-5 lg:grid-cols-12">
      <p class="label text-steel lg:col-span-3">Rechtliches</p>
      <h1 class="text-[clamp(2.4rem,5vw,4rem)] lg:col-span-9">{{ title }}</h1>
    </header>
    <div class="legal mt-12 space-y-5 text-lg text-steel lg:ml-[25%] lg:max-w-3xl lg:pl-2">
      <slot />
    </div>
  </article>
</template>

<style scoped>
.legal :deep(h2) {
  margin-top: 3rem;
  padding-top: 1.25rem;
  border-top: 1px solid var(--color-line);
  font-size: 1.6rem;
  color: var(--color-graphite);
}
.legal :deep(ul) {
  list-style: disc;
  padding-left: 1.25rem;
}
.legal :deep(a) {
  color: var(--color-frost-dark);
  text-decoration: underline;
  text-underline-offset: 3px;
}
</style>
