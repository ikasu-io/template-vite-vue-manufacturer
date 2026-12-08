<template>
  <section class="container-page flex min-h-[78svh] flex-col justify-center pt-28 pb-20">
    <div class="border-t border-graphite pt-5">
      <p class="label text-steel">Fehler 404 — außerhalb des Messbereichs</p>
      <p class="mt-10 text-[clamp(6rem,20vw,15rem)] leading-[0.9] font-light tracking-[-0.02em] tabular-nums" aria-hidden="true">
        404
      </p>
      <div class="bg-thermal mt-6 h-1.5 max-w-xl" aria-hidden="true" />
      <h1 class="mt-10 text-[clamp(2rem,4vw,3rem)]">Diese Seite gibt es nicht.</h1>
      <p class="mt-3 text-lg text-steel">Vielleicht hat sich die Adresse geändert.</p>
      <RouterLink
        to="/"
        class="mt-8 inline-flex h-12 items-center gap-3 bg-heat-dark px-6 font-medium text-white transition-colors hover:bg-graphite"
      >
        Zur Startseite <span aria-hidden="true">→</span>
      </RouterLink>
    </div>
  </section>
</template>
