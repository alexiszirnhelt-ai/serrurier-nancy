<script setup lang="ts">
import { Phone, Mail, Clock, MapPin } from 'lucide-vue-next'

const year = new Date().getFullYear()

const links = [
  { label: 'Services', href: '#services' },
  { label: 'Zone', href: '#zone' },
  { label: 'Avis', href: '#avis' },
  { label: 'Contact', href: '#contact' },
]
</script>

<template>
  <footer class="bg-gray-900 text-gray-300">
    <div class="mx-auto max-w-6xl px-4 py-12 grid grid-cols-1 md:grid-cols-3 gap-8">
      <div>
        <div class="text-xl font-bold text-white">Serrurier Nancy</div>
        <p class="mt-3 text-sm">
          Dépannage et sécurité de votre domicile, 24h/24 et 7j/7 à Nancy et dans la métropole.
        </p>
      </div>

      <div>
        <div class="font-semibold text-white">Navigation</div>
        <ul class="mt-3 space-y-2">
          <li v-for="link in links" :key="link.href">
            <a :href="link.href" class="text-sm hover:text-white">{{ link.label }}</a>
          </li>
        </ul>
      </div>

      <div>
        <div class="font-semibold text-white">Contact</div>
        <ul class="mt-3 space-y-2 text-sm">
          <li class="flex items-center gap-2"><Phone :size="16" /> 03 00 00 00 00</li>
          <li class="flex items-center gap-2"><Mail :size="16" /> contact@serrurier-nancy.fr</li>
          <li class="flex items-center gap-2"><Clock :size="16" /> 24h/24 · 7j/7</li>
          <li class="flex items-center gap-2"><MapPin :size="16" /> Nancy et Grand Nancy</li>
        </ul>
      </div>
    </div>

    <div class="border-t border-gray-800">
      <div class="mx-auto max-w-6xl px-4 py-6 text-sm text-gray-400 text-center">
        © {{ year }} Serrurier Nancy — Site fictif à but pédagogique.
      </div>
    </div>
  </footer>
</template>
