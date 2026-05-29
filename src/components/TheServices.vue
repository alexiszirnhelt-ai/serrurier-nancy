<script setup lang="ts">
import type { Component } from 'vue'
import { DoorOpen, Siren, Lock, Shield, KeyRound, Vault } from 'lucide-vue-next'

interface Service {
  icon: Component
  title: string
  description: string
}

const services: Service[] = [
  {
    icon: DoorOpen,
    title: 'Ouverture de porte',
    description: 'Porte claquée ou clé perdue ? On ouvre sans dégâts, en quelques minutes.',
  },
  {
    icon: Siren,
    title: 'Dépannage urgent',
    description: 'Une équipe disponible 24h/24 et 7j/7, partout à Nancy.',
  },
  {
    icon: Lock,
    title: 'Changement de serrure',
    description: 'Remplacement et réparation de tous types de serrures.',
  },
  {
    icon: Shield,
    title: 'Blindage de porte',
    description: 'Renforcez la sécurité de votre logement contre les effractions.',
  },
  {
    icon: KeyRound,
    title: 'Reproduction de clés',
    description: 'Double de clés simples ou sécurisées, rapidement.',
  },
  {
    icon: Vault,
    title: 'Pose de coffre-fort',
    description: 'Installation et ouverture de coffres-forts sécurisés.',
  },
]
</script>

<template>
  <section id="services" class="bg-white py-16 md:py-24">
    <div class="mx-auto max-w-6xl px-4">
      <h2 class="text-3xl md:text-4xl font-bold text-gray-900 text-center">Nos prestations</h2>
      <p class="mt-4 text-lg text-gray-600 text-center max-w-2xl mx-auto">
        Un serrurier qualifié pour tous vos besoins, du dépannage urgent à la sécurisation de votre
        domicile.
      </p>

      <div class="mt-12 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
        <div
          v-for="service in services"
          :key="service.title"
          class="rounded-xl border border-gray-200 p-6 text-center hover:shadow-lg transition"
        >
          <div class="mx-auto flex h-12 w-12 items-center justify-center rounded-lg bg-blue-100">
            <component :is="service.icon" :size="24" class="text-blue-600" />
          </div>
          <h3 class="mt-4 text-xl font-semibold text-gray-900">{{ service.title }}</h3>
          <p class="mt-2 text-gray-600">{{ service.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>
