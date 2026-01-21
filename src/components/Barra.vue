<script setup>
import { ref } from "vue";
defineProps({
    texto: {
        type: String,
        required: true,
    }
})

const topValue = ref(100);

const moverBarraArriba = () => {
    const slider = document.querySelector('.slider');
    if (topValue.value > 0) {
        topValue.value -= 10;
    }
};

const moverBarraAbajo = () => {
    const slider = document.querySelector('.slider');
    if (topValue.value < 100) {
        topValue.value += 10;
    }
};
</script>

<template>
    <div class="container">
        <button @click="moverBarraArriba" class="botonMas"></button>
        <div class="barra">
            <div class="slider" :style="{top: topValue +'%'}"></div>
        </div>
        <button @click="moverBarraAbajo" class="botonMenos"></button>
        <p class="valor">
            {{ texto }}
        </p>
    </div>
</template>

<style>

.botonMas, .botonMenos{
    border-radius: 50%;
    height: 10px;
    width: 10px;
}

.botonMas{
    background-color: black;
}

.botonMenos{
    background-color: #b5b5b5;
}

.container {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    position: relative;
}

.slider{
    border-radius: 50%;
    height: 15px;
    width: 15px;
    background-color: #b5b5b5;
    display: block;
    position: absolute;
    top: 100%;
    transform: translateY(-50%);
    left: calc(50% - 7.5px);
}

.barra {
    background-color: black;
    height: 350px;
    width: 10px;
    position: relative;
    border-radius: 15px;
}
</style>