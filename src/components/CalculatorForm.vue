<script setup>
defineProps({
  numero1: Number,
  numero2: Number,
  operacao: String,
})

defineEmits(['update:numero1', 'update:numero2', 'update:operacao'])
</script>

<template>
  <form class="form">
    <label>
      Primeiro número
      <input
        type="number"
        :value="numero1"
        @input="$emit('update:numero1', Number($event.target.value))"
      />
    </label>

    <label>
      Operação
      <select :value="operacao" @change="$emit('update:operacao', $event.target.value)">
        <option value="+">Soma</option>
        <option value="-">Subtração</option>
        <option value="*">Multiplicação</option>
        <option value="/">Divisão</option>
      </select>
    </label>

    <label>
      Segundo número
      <input
        type="number"
        :value="numero2"
        @input="$emit('update:numero2', Number($event.target.value))"
      />
    </label>
  </form>
</template>

<style scoped>
.form {
  display: grid;
  gap: 16px;
}

label {
  display: grid;
  gap: 8px;
  color: #374151;
  font-weight: 700;
}

input,
select {
  width: 100%;
  padding: 14px;
  border: 1px solid #d1d5db;
  border-radius: 10px;
  font-size: 18px;
}
</style>