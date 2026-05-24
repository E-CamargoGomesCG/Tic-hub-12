<template>
  <div class="min-h-screen bg-gray-50 dark:bg-gray-900 p-8 transition-colors duration-300">
    <div class="max-w-7xl mx-auto">

      <!-- Cabeçalho -->
      <header class="flex justify-between items-center mb-8">
        <h1 class="text-3xl font-bold text-gray-800 dark:text-white">Loja Virtual</h1>
        <Button
          :icon="isDark ? 'pi pi-sun' : 'pi pi-moon'"
          class="p-button-rounded p-button-text"
          @click="toggleDarkMode"
        />
      </header>

      <!-- Grade de produtos -->
      <div class="grid grid-cols-1 md:grid-cols-3 lg:grid-cols-4 gap-6 mb-12">
        <ProductCard
          v-for="product in products"
          :key="product.id"
          :product="product"
          @add-to-cart="addToCart"
        />
      </div>

      <!-- Seção do carrinho -->
      <section>
        <h2 class="text-2xl font-bold text-gray-800 dark:text-white mb-4">Carrinho</h2>

        <!-- Carrinho vazio -->
        <Card v-if="cart.length === 0" class="dark:bg-gray-800">
          <template #content>
            <p class="text-center text-gray-500 dark:text-gray-400 py-4">
              Seu carrinho está vazio. Adicione produtos para continuar.
            </p>
          </template>
        </Card>

        <!-- Carrinho com itens -->
        <div v-else class="bg-white dark:bg-gray-800 rounded-xl shadow-lg p-6">

          <!-- Botão esvaziar -->
          <div class="flex justify-end mb-4">
            <Button
              label="Esvaziar Carrinho"
              icon="pi pi-trash"
              severity="danger"
              outlined
              @click="confirmClearCart"
            />
          </div>

          <!-- Lista de itens com DataView -->
          <DataView :value="cart" dataKey="product.id">
            <template #list="slotProps">
              <div class="flex flex-col gap-4">
                <div
                  v-for="(item, index) in slotProps.items"
                  :key="index"
                  class="flex items-center justify-between p-4 border rounded-lg dark:border-gray-700"
                >
                  <!-- Nome e subtotal -->
                  <div class="flex flex-col">
                    <span class="font-bold text-gray-800 dark:text-white">
                      {{ item.product.name }}
                    </span>
                    <span class="text-sm text-gray-500 dark:text-gray-400">
                      Subtotal: R$ {{ (item.product.price * item.quantity).toFixed(2) }}
                    </span>
                  </div>

                  <!-- Controle de quantidade -->
                  <InputNumber
                    v-model="item.quantity"
                    showButtons
                    buttonLayout="horizontal"
                    :min="1"
                    class="w-32"
                  >
                    <template #incrementbuttonicon>
                      <span class="pi pi-plus" />
                    </template>
                    <template #decrementbuttonicon>
                      <span class="pi pi-minus" />
                    </template>
                  </InputNumber>
                </div>
              </div>
            </template>
          </DataView>

          <!-- Total -->
          <div class="mt-6 text-right">
            <h3 class="text-xl font-bold text-gray-800 dark:text-white">
              Total: R$ {{ cartTotal.toFixed(2) }}
            </h3>
          </div>
        </div>
      </section>

      <!-- Dialog de confirmação -->
      <ConfirmDialog />

    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue'
import ProductCard from './components/ProductCard.vue'
import Button from 'primevue/button'
import Card from 'primevue/card'
import DataView from 'primevue/dataview'
import InputNumber from 'primevue/inputnumber'
import ConfirmDialog from 'primevue/confirmdialog'
import { Product, CartItem } from './types'

export default defineComponent({
  name: 'App',
  components: {
    ProductCard,
    Button,
    Card,
    DataView,
    InputNumber,
    ConfirmDialog
  },
  data() {
    return {
      isDark: false,
      products: [
        {
          id: 1,
          name: 'Teclado Mecânico',
          price: 450.00,
          description: 'Teclado com switch brown, ideal para digitação e jogos.'
        },
        {
          id: 2,
          name: 'Mouse Sem Fio',
          price: 200.00,
          description: 'Mouse ergonômico com conexão 2.4GHz e longa duração de bateria.'
        },
        {
          id: 3,
          name: 'Monitor IPS 24"',
          price: 899.00,
          description: 'Monitor Full HD com painel IPS, cores fiéis e bordas finas.'
        },
        {
          id: 4,
          name: 'Headset Gamer',
          price: 350.00,
          description: 'Headset com som surround virtual e microfone com cancelamento de ruído.'
        }
      ] as Product[],
      cart: [] as CartItem[]
    }
  },
  computed: {
    cartTotal(): number {
      return this.cart.reduce((total, item) => {
        return total + (item.product.price * item.quantity)
      }, 0)
    }
  },
  mounted() {
    this.isDark = document.documentElement.classList.contains('dark')
  },
  methods: {
    addToCart(product: Product) {
      // Verifica se o produto já está no carrinho
      const itemExistente = this.cart.find(item => item.product.id === product.id)

      if (itemExistente) {
        itemExistente.quantity++
      } else {
        this.cart.push({ product, quantity: 1 })
      }
    },

    confirmClearCart() {
      this.$confirm.require({
        message: 'Tem certeza de que deseja remover todos os itens do carrinho?',
        header: 'Confirmação',
        icon: 'pi pi-exclamation-triangle',
        acceptProps: {
          label: 'Sim',
          severity: 'danger'
        },
        rejectProps: {
          label: 'Não',
          severity: 'secondary',
          outlined: true
        },
        accept: () => {
          this.cart = []
        }
      })
    },

    toggleDarkMode() {
      this.isDark = !this.isDark
      if (this.isDark) {
        document.documentElement.classList.add('dark')
      } else {
        document.documentElement.classList.remove('dark')
      }
    }
  }
})
</script>
