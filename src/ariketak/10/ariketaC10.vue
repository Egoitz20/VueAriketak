<script setup>
import { ref } from 'vue'

const nombre = ref('')
const apellidos = ref('')
const telefono = ref('')
const email = ref('')

const errores = ref({
  errNombre: 'Falta por rellenar el campo Nombre',
  errApellidos: 'Falta por rellenar el campo Apellidos',
  errTelefono: 'Falta por rellenar el campo Telefono',
  errEmail: 'Falta por rellenar el campo Email',
})

function revisarEnvio() {}
</script>

<template>
  <form @submit.prevent="enviar">
    <label>Nombre:</label>
    <br />
    <input type="text" name="nombre" id="nombre" placeholder="Nombre..." v-model.trim="nombre" />
    <span v-if="errores.errNombre">
      {{ errores.errNombre }}
    </span>
    <br />
    <label>Apellidos:</label>
    <br />
    <input
      type="text"
      name="apellidos"
      id="apellidos"
      placeholder="Apellidos..."
      v-model.trim="apellidos"
    />
    <span v-if="errores.errApellidos">
      {{ errores.errApellidos }}
    </span>
    <br />
    <label>Telefono:</label>
    <br />
    <input
      type="number"
      name="telefono"
      id="telefono"
      placeholder="Telefono..."
      v-model.trim="telefono"
    />
    <span v-if="errores.errTelefono">
      {{ errores.errTelefono }}
    </span>
    <br />
    <label>Email:</label>
    <br />
    <input type="email" name="email" id="email" placeholder="Email..." v-model.trim="email" />
    <span v-if="errores.errEmail">
      {{ errores.errEmail }}
    </span>
    <br />
    <input type="submit" value="Enviar" />
  </form>
</template>
