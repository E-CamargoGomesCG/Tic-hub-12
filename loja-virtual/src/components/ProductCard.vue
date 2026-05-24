<template>
  <Card class="shadow-lg rounded-xl overflow-hidden dark:bg-gray-800">
    <template #header>
      <div v-if="product.image" class="w-full h-48 bg-gray-200">
        <img :src="product.image" :alt="product.name" class="object-cover w-full h-full" />
      </div>
    </template>

    <template #title>
      <span class="text-lg font-bold dark:text-white">{{ product.name }}</span>
    </template>

    <template #subtitle>
      <span class="text-green-600 dark:text-green-400 font-semibold text-xl">
        R$ {{ product.price.toFixed(2) }}
      </span>
    </template>

    <template #content>
      <p class="text-sm text-gray-600 dark:text-gray-300">
        {{ product.description }}
      </p>
    </template>

    <template #footer>
      <Button
        label="Adicionar ao carrinho"
        icon="pi pi-shopping-cart"
        class="w-full"
        @click="$emit('add-to-cart', product)"
      />
    </template>
  </Card>
</template>

<script lang="ts">
import { defineComponent, PropType } from 'vue'
import Card from 'primevue/card'
import Button from 'primevue/button'
import { Product } from '../types'

export default defineComponent({
  name: 'ProductCard',
  components: {
    Card,
    Button
  },
  props: {
    product: {
      type: Object as PropType<Product>,
      required: true
    }
  },
  emits: ['add-to-cart']
})
</script>
