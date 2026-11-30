<script setup>
import { ref, computed } from 'vue'

const precio = ref(25)
const cantidad = ref(3)

const total = computed(() => {
  return precio.value * cantidad.value
})

/* function incrementarPrecio() {
  precio.value++
}

function decrementarPrecio() {
  precio.value--
}

function incrementarCantidad() {
  cantidad.value++
}

function decrementarCantidad() {
  cantidad.value--
} */

/*
function incrementar(variable) {
  variable.value++
}

function decrementar(variable) {
  variable.value--
} */
</script>

<template>
  <p>Total: {{ total }} €</p>

  <p>Precio</p>
  <button @click="incrementarPrecio">Incrementar</button>
  <p>{{ precio }}</p>
  <button @click="decrementarPrecio">Decrementar</button>
  <p>Cantidad</p>
  <button @click="incrementarCantidad">Incrementar</button>
  <p>{{ cantidad }}</p>
  <button @click="decrementarCantidad">Decrementar</button>

  <!--
  <p>Precio</p>
  <button @click="incrementar(precio)">Incrementar</button>
  <p>{{ precio }}</p>
  <button @click="decrementar(precio)">Decrementar</button>
  <p>Cantidad</p>
  <button @click="incrementar(cantidad)">Incrementar</button>
  <p>{{ cantidad }}</p>
  <button @click="decrementar(cantidad)">Decrementar</button>
</template>
--></template>
