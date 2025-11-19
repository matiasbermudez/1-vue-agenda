<script setup lang="ts">

import ListaDeContactos from './components/ListaDeContactos.vue';
import FormularioBuscador from './components/FormularioBuscador.vue';
import { listaPrincipalDeContactos } from './constants/ListaDeContactos';
import { ref } from 'vue';
const title = 'Agenda App with Vue 3 and Vite'

const refListaDeContactos = ref(listaPrincipalDeContactos());
const limpiarArray = () => {
  refListaDeContactos.value = [];
}
const cargarArray = () => {
  refListaDeContactos.value = listaPrincipalDeContactos();
}
const buscarContactoEnLaLista = (nombre: string) => {
  console.log('evento en App - nombre:', nombre);
  const resultado = listaPrincipalDeContactos().filter(
    (contacto) =>
      contacto.name.toLowerCase().includes(nombre.toLowerCase())
  );
  refListaDeContactos.value = resultado;
  console.log(`Resultado de la búsqueda:`, resultado);
};
const eliminarContacto = (id: number) => {
  console.log('Eliminando contacto con id:', id);
  refListaDeContactos.value = refListaDeContactos.value.filter(
    (contacto) => contacto.id !== id
  );
};
</script>

<template>
  <div class="flex flex-col justify-center items-center mt-20 w-full">


    <h1 class="titulo text-2xl">{{ title }}</h1>
    <FormularioBuscador :listaDeContactos="refListaDeContactos" @buscar-contacto="buscarContactoEnLaLista" />
    <ListaDeContactos :listaDeContactos="refListaDeContactos" @borrar-contacto="eliminarContacto" />
  </div>
  <div class="w-full flex justify-center">
    <button class=" bg-red-500 w-full h-20" @click="limpiarArray()">LimpiarArray</button>
    <button class="bg-green-500 w-full h-20" @click="cargarArray()">CargarArray</button>
  </div>
</template>

<style scoped></style>
