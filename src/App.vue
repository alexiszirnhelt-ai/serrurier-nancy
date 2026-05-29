<script setup lang="ts">
import TheHeader from '@/components/TheHeader.vue'
import TheHero from '@/components/TheHero.vue'
import TheTrustBar from '@/components/TheTrustBar.vue'
import TheServices from '@/components/TheServices.vue'
import TheZone from '@/components/TheZone.vue'
import TheAvis from '@/components/TheAvis.vue'
import TheFaq from '@/components/TheFaq.vue'
import TheContact from '@/components/TheContact.vue'
import TheFooter from '@/components/TheFooter.vue'
</script>

<template>
  <a
    href="#main"
    class="sr-only focus:not-sr-only focus:absolute focus:top-2 focus:left-2 focus:z-50 focus:rounded-lg focus:bg-white focus:px-4 focus:py-2 focus:shadow"
  >
    Aller au contenu
  </a>
  <TheHeader />
  <main id="main">
    <TheHero />
    <TheTrustBar />
    <TheServices />
    <TheZone />
    <TheAvis />
    <TheFaq />
    <TheContact />
  </main>
  <TheFooter />
</template>

<style scoped></style>
