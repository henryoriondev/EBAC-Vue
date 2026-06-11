<script setup>
import { computed, ref } from 'vue'

import CalculatorForm from './components/CalculatorForm.vue'
import CalculatorResult from './components/CalculatorResult.vue'

const numero1 = ref(0)
const numero2 = ref(0)
const operacao = ref('+')

const resultado = computed(() => {
  const n1 = Number(numero1.value)
  const n2 = Number(numero2.value)

  switch (operacao.value) {
    case '+':
      return n1 + n2

    case '-':
      return n1 - n2

    case '*':
      return n1 * n2

    case '/':
      return n2 !== 0
        ? n1 / n2
        : 'Não é possível dividir por zero'

    default:
      return 0
  }
})
</script>

<template>
  <main class="app">
    <section class="calculator">
      <h1>Calculadora Vue.js</h1>

      <CalculatorForm
        v-model:numero1="numero1"
        v-model:numero2="numero2"
        v-model:operacao="operacao"
      />

      <CalculatorResult :resultado="resultado" />
    </section>
  </main>
</template>