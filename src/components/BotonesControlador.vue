<script setup>
import stop from '../assets/images/boton-stop.png'
import play from '../assets/images/boton-play.png'
import fw from '../assets/images/boton-fw.png'
import rw from '../assets/images/boton-rw.png'
import eject from '../assets/images/boton-eject.png'

const props = defineProps({
  boton: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['accion'])

let imagen = ''

switch (props.boton) {
  case 'stop':
    imagen = stop
    break
  case 'play':
    imagen = play
    break
  case 'fw':
    imagen = fw
    break
  case 'rw':
    imagen = rw
    break
  case 'eject':
    imagen = eject
    break
}

function pulsar() {
  emit('accion', props.boton)
}
</script>

<template>
  <div class="boton" @click="pulsar">
    <img :src="imagen" :alt="boton" />
  </div>
</template>

<style scoped>
.boton {
  height: 55px;
  width: 55px;
  background-color: black;
  border-radius: 15px;

  display: flex;
  justify-content: center;
  align-items: center;

  cursor: pointer;
}

.boton img {
  width: 70%;
  height: 70%;
  object-fit: contain;
}
</style>
