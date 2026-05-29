<script setup lang="ts">
import { ref } from 'vue'
import { ChevronDown } from 'lucide-vue-next'

interface FaqItem {
  question: string
  answer: string
}

const faqs: FaqItem[] = [
  {
    question: 'En combien de temps intervenez-vous ?',
    answer: 'En moyenne 20 à 30 minutes à Nancy et dans la métropole, 24h/24 et 7j/7.',
  },
  {
    question: 'Le devis est-il vraiment gratuit ?',
    answer: 'Oui : nous annonçons le prix avant toute intervention, sans frais cachés.',
  },
  {
    question: 'Intervenez-vous la nuit et le week-end ?',
    answer: 'Oui, nos équipes sont disponibles à toute heure, y compris les jours fériés.',
  },
  {
    question: 'Quels moyens de paiement acceptez-vous ?',
    answer: 'Carte bancaire, espèces et chèque. Une facture vous est systématiquement remise.',
  },
  {
    question: 'Ouvrez-vous une porte sans dégâts ?',
    answer:
      'Dans la grande majorité des cas, oui : nous privilégions une ouverture fine non destructive.',
  },
]

const openIndex = ref<number | null>(null)

function toggle(index: number) {
  openIndex.value = openIndex.value === index ? null : index
}
</script>

<template>
  <section class="bg-gray-50 py-16 md:py-24">
    <div class="mx-auto max-w-3xl px-4">
      <h2 class="text-3xl md:text-4xl font-bold text-gray-900 text-center">Questions fréquentes</h2>

      <div class="mt-12">
        <div v-for="(faq, index) in faqs" :key="faq.question" class="border-b border-gray-200">
          <button
            @click="toggle(index)"
            class="flex w-full items-center justify-between py-4 text-left"
          >
            <span class="font-medium text-gray-900">{{ faq.question }}</span>
            <ChevronDown
              :size="20"
              class="text-gray-500 transition-transform shrink-0"
              :class="openIndex === index ? 'rotate-180' : ''"
            />
          </button>
          <p v-show="openIndex === index" class="pb-4 text-gray-600">{{ faq.answer }}</p>
        </div>
      </div>
    </div>
  </section>
</template>
