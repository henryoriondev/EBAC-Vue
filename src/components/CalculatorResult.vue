<script setup>
defineProps({
  resultado: [Number, String],
})
</script>

<template>
  <div class="result">
    <span>Resultado</span>
    <strong>{{ resultado }}</strong>
  </div>
</template>

<style scoped>
.result {
  margin-top: 24px;
  padding: 20px;
  background-color: #eff6ff;
  border-radius: 14px;
  text-align: center;
}

.result span {
  display: block;
  color: #4b5563;
  margin-bottom: 8px;
}

.result strong {
  font-size: 32px;
  color: #1d4ed8;
}
</style>