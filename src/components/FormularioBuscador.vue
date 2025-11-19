<script setup lang="ts">
import { ref } from 'vue';


const contactoABuscar = (ref('') as unknown) as string
const emit = defineEmits<{
  (e: 'buscar-contacto', nombre: string): void
}>()
const buscarContacto = (nombre: string) => {
  console.log(`Buscando contacto: ${nombre}`);
  emit('buscar-contacto', nombre);
} 

</script>
<template>
    <div class="flex flex-col">
      <input type="text" v-model="contactoABuscar" @input="buscarContacto(contactoABuscar)"
        placeholder="Ingrese nombre del contacto" 
        class=" bg-black w-70 h-12  text-[1.5rem]"/>
      <button @click="buscarContacto(contactoABuscar)" class="bg-red-400  text-black w-70 h-12 ">Buscar Contacto</button>
      
      </div>
</template>

  
<style>
</style>