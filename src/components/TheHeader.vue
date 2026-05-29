<script setup lang="ts">
import { ref } from 'vue'
import { Menu, X } from 'lucide-vue-next'

const isOpen = ref(false)

const links = [
  { label: 'Services', href: '#services' },
  { label: 'Zone', href: '#zone' },
  { label: 'Avis', href: '#avis' },
]

function close() {
  isOpen.value = false
}
</script>

<template>
  <header class="sticky top-0 z-50 bg-white border-b border-gray-200">
    <div class="mx-auto max-w-6xl px-4 py-4 flex items-center justify-between">
      <span class="text-xl font-bold text-gray-900">Serrurier Nancy</span>

      <nav class="hidden md:flex items-center gap-6">
        <a
          v-for="link in links"
          :key="link.href"
          :href="link.href"
          class="text-gray-700 hover:text-blue-600"
        >
          {{ link.label }}
        </a>
      </nav>

      <a
        href="tel:+33000000000"
        class="hidden md:inline-block rounded-lg bg-blue-600 px-4 py-2 text-white font-medium hover:bg-blue-700"
      >
        Appeler
      </a>

      <button
        @click="isOpen = !isOpen"
        class="md:hidden text-gray-700"
        :aria-label="isOpen ? 'Fermer le menu' : 'Ouvrir le menu'"
      >
        <X v-if="isOpen" :size="28" />
        <Menu v-else :size="28" />
      </button>
    </div>

    <Transition
      enter-active-class="transition-all duration-400 ease-out overflow-hidden"
      enter-from-class="max-h-0 opacity-0"
      enter-to-class="max-h-96 opacity-100"
      leave-active-class="transition-all duration-350 ease-in overflow-hidden"
      leave-from-class="max-h-96 opacity-100"
      leave-to-class="max-h-0 opacity-0"
    >
      <nav v-show="isOpen" class="md:hidden border-t border-gray-200 px-4 py-4 flex flex-col gap-4">
        <a
          v-for="link in links"
          :key="link.href"
          :href="link.href"
          @click="close"
          class="text-gray-700 hover:text-blue-600"
        >
          {{ link.label }}
        </a>
        <a
          href="tel:+33000000000"
          @click="close"
          class="rounded-lg bg-blue-600 px-4 py-2 text-white font-medium text-center hover:bg-blue-700"
        >
          Appeler
        </a>
      </nav>
    </Transition>
  </header>
</template>
