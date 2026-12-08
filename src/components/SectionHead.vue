<script setup lang="ts">
// Kopf jedes Abschnitts, wie ein Blatt in einem Datenblatt: links Nummer und
// Name des Blatts, rechts Überschrift und Einleitung, darüber eine feine Linie.
defineProps<{
  /** Laufende Nummer, z. B. "01". */
  number: string
  /** Name des Abschnitts in der Randspalte. */
  label: string
  /** id der Überschrift, für aria-labelledby des Abschnitts. */
  titleId: string
  /** Auf dunklem Grund. */
  dark?: boolean
}>()
</script>

<template>
  <header
    class="grid gap-x-8 gap-y-5 border-t pt-5 lg:grid-cols-12"
    :class="dark ? 'border-white/20' : 'border-graphite'"
  >
    <p class="label flex gap-3 lg:col-span-3" :class="dark ? 'text-white/70' : 'text-steel'">
      <span :class="dark ? 'text-white' : 'text-graphite'">{{ number }}</span>
      <span>{{ label }}</span>
    </p>
    <div class="lg:col-span-9">
      <h2 :id="titleId" class="max-w-4xl text-[clamp(2.1rem,4.2vw,3.4rem)]">
        <slot name="title" />
      </h2>
      <div v-if="$slots.default" class="mt-5 max-w-2xl text-lg" :class="dark ? 'text-white/75' : 'text-steel'">
        <slot />
      </div>
    </div>
  </header>
</template>
