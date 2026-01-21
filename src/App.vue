<script setup>
import {ref} from "vue"
import Barra from './components/Barra.vue'
import BotonesControlador from './components/BotonesControlador.vue'
import Pletina from './components/Pletina.vue'
import cancion1 from './assets/media/cancion1.mp3'		
import cancion2 from './assets/media/cancion2.mp3'
import cancion3 from './assets/media/cancion3.mp3'		
import cancion4 from './assets/media/cancion4.mp3'


const Playlist = [
  { nombre: 'Cancion 1', src: cancion1},
  { nombre: 'Cancion 2', src: cancion2},
  { nombre: 'Cancion 3', src: cancion3},
  { nombre: 'Cancion 4', src: cancion4},
]

const cancionActual = ref(0)

const audio = new Audio(Playlist[cancionActual.value].src)

function cargarCancion(){
  audio.pause()
  audio.currentTime = 0
  audio.src = Playlist[cancionActual.value].src
  audio.load()
}

function siguienteCancion(){
  cancionActual.value = (cancionActual.value + 1) % Playlist.length
  cargarCancion()
  audio.play()
}

function cancionAnterior() {
  cancionActual.value =
    (cancionActual.value - 1 + Playlist.length) % Playlist.length
  cargarCancion()
  audio.play()
}

function manejarAccion(accion) {
  console.log('Accion recibida:', accion)
  switch (accion) {
    case 'play':
      audio.play()
      break

    case 'stop':
      audio.pause()
      audio.currentTime = 0
      break

    case 'fw':
      siguienteCancion()
      break

    case 'rw':
      cancionAnterior()
      break

    case 'eject':
      audio.pause()
      audio.currentTime = 0
      break
  }
}
</script>

<template>
  <main>
    <Barra texto="32" />
    <Barra texto="64" />
    <Barra texto="125" />
    <Barra texto="256" />
    <Barra texto="500" />
    <Barra texto="1k" />
    <Barra texto="2k" />
    <Barra texto="4k" />
    <Barra texto="8k" />
    <Barra texto="16k" />
  </main> 

  <Pletina />

  <section class="controlador">
    <BotonesControlador boton="stop" @accion="manejarAccion" />
    <BotonesControlador boton="play" @accion="manejarAccion" />
    <BotonesControlador boton="rw" @accion="manejarAccion" />
    <BotonesControlador boton="fw" @accion="manejarAccion" />
    <BotonesControlador boton="eject" @accion="manejarAccion" />
  </section>
  
</template>

<style scoped>
main {
  display: flex;
  gap: 30px;
  justify-content: center;
  margin-bottom: 30px;
}

.controlador {
  display: flex;
  justify-content: center;
  gap: 15px;
}
</style>