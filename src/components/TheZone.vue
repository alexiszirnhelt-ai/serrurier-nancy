<script setup lang="ts">
import { MapPin } from 'lucide-vue-next'

const quartiers: string[] = [
  'Centre-ville',
  'Vieille Ville',
  'Saint-Pierre',
  'Mon Désert',
  'Haussonville',
  'Boudonville',
  'Vandœuvre-lès-Nancy',
  'Laxou',
  'Maxéville',
  'Saint-Max',
]
</script>

<template>
  <section id="zone" class="bg-gray-50 py-16 md:py-24">
    <div class="mx-auto max-w-6xl px-4">
      <h2 class="text-3xl md:text-4xl font-bold text-gray-900 text-center">
        Notre zone d'intervention
      </h2>
      <p class="mt-4 text-lg text-gray-600 text-center max-w-2xl mx-auto">
        Nous intervenons rapidement à Nancy et dans toute la métropole du Grand Nancy.
      </p>

      <div class="mt-12 grid grid-cols-1 lg:grid-cols-2 gap-10 items-center">
        <div>
          <h3 class="text-xl font-semibold text-gray-900">Quartiers et communes desservis</h3>
          <ul class="mt-4 grid grid-cols-2 gap-3">
            <li
              v-for="quartier in quartiers"
              :key="quartier"
              class="flex items-center gap-2 text-gray-700"
            >
              <MapPin :size="18" class="text-blue-600 shrink-0" />
              {{ quartier }}
            </li>
          </ul>
        </div>

        <div>
          <iframe
            src="https://maps.google.com/maps?q=Nancy,France&z=13&output=embed"
            class="w-full h-80 rounded-xl border-0"
            loading="lazy"
            title="Carte de notre zone d'intervention à Nancy"
          ></iframe>
        </div>
      </div>
    </div>
  </section>
</template>
