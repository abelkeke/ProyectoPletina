<script setup>
import imagenCasette from '../assets/images/imagen-casette-dos.png'

import {ref} from "vue";    
</script>
<template>
    <div class="pletina">
        <img :src="imagenCasette" alt="">
    </div>
</template>
<style>
    .pletina{
        width: 500px;
        height: 315px;
        background-image: url('../assets/images/carbon_fibre.webp');
        margin-bottom: 25px;
    }
    img{
        width: 100%;
        height: 100%;
    }
</style>