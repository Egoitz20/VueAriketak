<script setup>
function mostrarEvento(evento) {
  console.log(evento)
  console.log(evento.target)
}
</script>
<template>
  <button @click="mostrarEvento">Pulsar</button>
</template>
