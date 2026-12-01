<script setup>
import AriketaC3 from './ariketak/03/ariketaC3.vue'
import ariketaC4 from './ariketak/04/ariketaC4.vue'
import AriketaC5 from './ariketak/05/ariketaC5.vue'
import AriketaC8 from './ariketak/08/ariketaC8.vue'
import AriketaC10 from './ariketak/10/ariketaC10.vue'
import AriketaC11 from './ariketak/11/ariketaC11.vue'
import ref from './ejemplos/ref.vue'
import computed from './ejemplos/computed.vue'
import evento from './ejemplos/evento.vue'
// import cabeceraH1 from './components/cabeceraH1.vue'
// import cabeceraNueva from './components/cabeceraNueva.vue'
// import ejemploBoton from './components/ejemploBoton.vue';
const visualizacion = true
</script>

<template>
  <h1>03 Ariketa</h1>
  <div class="A03">
    <ariketaC3 />
    <ariketaC3 />
    <ariketaC3 />
  </div>

  <h1>04 Ariketa</h1>
  <div class="A04">
    <ariketaC4 />
    <ariketaC4 />
    <ariketaC4 />
  </div>

  <h1>05 Ariketa</h1>

  <div class="A05">
    <ariketaC5 v-if="visualizacion" />
  </div>

  <h1>Ejeemplos reactividad</h1>

  <div class="EJref">
    <h2>Ref</h2>
    <ref />
  </div>
  <div>
    <h2>Computed</h2>
    <computed />
  </div>

  <div>
    <h2>Eventos</h2>
    <evento />
  </div>

  <h1>08 Ariketa</h1>
  <div class="A08">
    <AriketaC8 />
  </div>

  <h1>10 Ariketa</h1>
  <div class="A10">
    <AriketaC10 />
  </div>

  <h1>11 Ariketa</h1>
  <div class="A10">
    <AriketaC11 />
  </div>
</template>

<style scoped>
.A03 {
  display: flex;
  flex-wrap: wrap;
}

.A04 {
  display: flex;
  flex-wrap: wrap;
}
</style>
