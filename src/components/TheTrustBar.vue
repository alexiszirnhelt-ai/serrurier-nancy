<script setup lang="ts">
import type { Component } from 'vue'
import { Clock, Zap, Receipt, ShieldCheck } from 'lucide-vue-next'

interface TrustItem {
  icon: Component
  label: string
}

const items: TrustItem[] = [
  { icon: Clock, label: 'Disponible 24h/24' },
  { icon: Zap, label: 'Intervention rapide' },
  { icon: Receipt, label: 'Devis gratuit' },
  { icon: ShieldCheck, label: 'Artisan certifié' },
]
</script>

<template>
  <section class="bg-white border-y border-gray-200">
    <div class="mx-auto max-w-6xl px-4 py-6 grid grid-cols-2 md:grid-cols-4 gap-6">
      <div v-for="item in items" :key="item.label" class="flex items-center gap-3">
        <component :is="item.icon" :size="28" class="text-blue-600" />
        <span class="font-medium text-gray-800">{{ item.label }}</span>
      </div>
    </div>
  </section>
</template>
