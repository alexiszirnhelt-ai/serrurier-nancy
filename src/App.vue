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
  <TheHeader />
  <main>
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
