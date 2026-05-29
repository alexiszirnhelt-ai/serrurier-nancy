<script setup lang="ts">
import { ref } from 'vue'

const name = ref('')
const phone = ref('')
const message = ref('')
const submitted = ref(false)

function handleSubmit() {
  console.log('Demande envoyée :', { name: name.value, phone: phone.value, message: message.value })
  submitted.value = true
  name.value = ''
  phone.value = ''
  message.value = ''
}
</script>

<template>
  <section id="contact" class="bg-white py-16 md:py-24">
    <div class="mx-auto max-w-xl px-4">
      <h2 class="text-3xl md:text-4xl font-bold text-gray-900 text-center">
        Demander un devis gratuit
      </h2>
      <p class="mt-4 text-lg text-gray-600 text-center">
        Décrivez votre besoin, on vous rappelle au plus vite.
      </p>

      <p v-if="submitted" class="mt-8 rounded-lg bg-green-100 px-4 py-3 text-green-800 text-center">
        Merci ! Votre demande a bien été envoyée, nous vous recontactons rapidement.
      </p>

      <form @submit.prevent="handleSubmit" class="mt-8 flex flex-col gap-4">
        <div>
          <label for="name" class="block font-medium text-gray-700">Nom</label>
          <input
            id="name"
            v-model="name"
            type="text"
            required
            class="mt-1 w-full rounded-lg border border-gray-300 px-4 py-2 focus:border-blue-500 focus:outline-none"
          />
        </div>

        <div>
          <label for="phone" class="block font-medium text-gray-700">Téléphone</label>
          <input
            id="phone"
            v-model="phone"
            type="tel"
            required
            class="mt-1 w-full rounded-lg border border-gray-300 px-4 py-2 focus:border-blue-500 focus:outline-none"
          />
        </div>

        <div>
          <label for="message" class="block font-medium text-gray-700">Message</label>
          <textarea
            id="message"
            v-model="message"
            rows="4"
            required
            class="mt-1 w-full rounded-lg border border-gray-300 px-4 py-2 focus:border-blue-500 focus:outline-none"
          ></textarea>
        </div>

        <button
          type="submit"
          class="rounded-lg bg-blue-600 px-6 py-3 text-white font-medium hover:bg-blue-700"
        >
          Envoyer ma demande
        </button>
      </form>
    </div>
  </section>
</template>
