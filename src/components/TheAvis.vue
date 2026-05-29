<script setup lang="ts">
import { Star } from 'lucide-vue-next'

interface Avis {
  name: string
  location: string
  rating: number
  text: string
}

const avisList: Avis[] = [
  {
    name: 'Marie L.',
    location: 'Centre-ville',
    rating: 5,
    text: 'Porte claquée un dimanche soir : intervention en 20 minutes, sans dégâts. Tarif annoncé respecté, je recommande vivement.',
  },
  {
    name: 'Thomas D.',
    location: 'Vandœuvre',
    rating: 5,
    text: 'Changement de serrure rapide et soigné après une tentative de cambriolage. Serrurier sérieux et professionnel.',
  },
  {
    name: 'Sophie B.',
    location: 'Saint-Pierre',
    rating: 4,
    text: 'Dépannage de nuit efficace, une légère attente mais un travail impeccable. Merci !',
  },
]
</script>

<template>
  <section id="avis" class="bg-white py-16 md:py-24">
    <div class="mx-auto max-w-6xl px-4">
      <h2 class="text-3xl md:text-4xl font-bold text-gray-900 text-center">
        Ils nous font confiance
      </h2>
      <p class="mt-4 text-lg text-gray-600 text-center max-w-2xl mx-auto">
        La satisfaction de nos clients à Nancy est notre meilleure publicité.
      </p>

      <div class="mt-12 grid grid-cols-1 md:grid-cols-3 gap-6">
        <div
          v-for="avis in avisList"
          :key="avis.name"
          class="rounded-xl border border-gray-200 p-6"
        >
          <div class="flex gap-1">
            <Star
              v-for="n in 5"
              :key="n"
              :size="18"
              :class="n <= avis.rating ? 'text-yellow-400 fill-yellow-400' : 'text-gray-300'"
            />
          </div>
          <p class="mt-4 text-gray-700">{{ avis.text }}</p>
          <div class="mt-4 font-semibold text-gray-900">{{ avis.name }}</div>
          <div class="text-sm text-gray-500">{{ avis.location }}</div>
        </div>
      </div>
    </div>
  </section>
</template>
