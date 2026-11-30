<script setup>
import { ref } from 'vue'

const contador = ref(0)

function incrementar() {
  contador.value++
}

function decrementar() {
  contador.value--
}
</script>
<template>
  <p>Contador: {{ contador }}</p>

  <button @click="incrementar">Incrementar</button>

  <!-- el boton al llegar a 0 se vuelve false y desaparece. -->
  <button @click="decrementar" v-if="contador">Decrementar</button>
</template>
