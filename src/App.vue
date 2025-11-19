<script setup lang="ts">

import ListaDeContactos from './components/ListaDeContactos.vue';
import FormularioBuscador from './components/FormularioBuscador.vue';
import { listaPrincipalDeContactos } from './constants/ListaDeContactos';
import { ref } from 'vue';
import ModalEditarContacto from './components/ModalEditarContacto.vue';
type Contacto = {
    id: number;
    name:  string;
    phone: string;
    email: string;
    recompensa?: number;
}
const title = 'Agenda App with Vue 3 and Vite'
const listaOriginal = ref<Contacto[]>(listaPrincipalDeContactos());
const refListaDeContactos = ref<Contacto[]>([...listaOriginal.value]);
const limpiarArray = () => {
  refListaDeContactos.value = [];
}


const cargarArray = () => {
  refListaDeContactos.value = listaPrincipalDeContactos();
}


const buscarContactoEnLaLista = (nombre: string) => {
  if (!nombre.trim()) {
    refListaDeContactos.value = [...listaOriginal.value];
    return;
  }

  const lower = nombre.toLowerCase();

  refListaDeContactos.value = listaOriginal.value.filter(
    (contacto) =>
      contacto.name.toLowerCase().includes(lower)
  );
};


const eliminarContacto = (id: number) => {
  refListaDeContactos.value = refListaDeContactos.value.filter(
    (contacto) => contacto.id !== id
  );
};


const contactoSeleccionado = ref<Contacto >({
  id: 0,
  name: '',
  phone: '',
  email: ''
});
const mostrarModal = ref(false);
const abrirModal = (contacto: Contacto) => {
  contactoSeleccionado.value = contacto;
  mostrarModal.value = true;
};


const guardarContactoEditado = (contactoEditado: Contacto) => {
  const index = refListaDeContactos.value.findIndex(
    (contacto) => contacto.id === contactoEditado.id
  );
  if (index !== -1) {
    refListaDeContactos.value[index] = contactoEditado;
    listaOriginal.value[index] = contactoEditado;
  }
  mostrarModal.value = false;
};

</script>

<template>
  <div class="flex flex-col justify-center items-center mt-20 w-full">


    <h1 class="titulo text-2xl">{{ title }}</h1>
    <FormularioBuscador :listaDeContactos="refListaDeContactos" @buscar-contacto="buscarContactoEnLaLista" />
    <ListaDeContactos :listaDeContactos="refListaDeContactos" @borrar-contacto="eliminarContacto" @editar-contacto="abrirModal" />
  </div>
  <ModalEditarContacto v-if="mostrarModal" :contacto="contactoSeleccionado" @cerrar="mostrarModal=false" @guardar="guardarContactoEditado"/>
  <div class="w-full flex justify-center">
    <button class=" bg-red-500 w-full h-20" @click="limpiarArray()">LimpiarArray</button>
    <button class="bg-green-500 w-full h-20" @click="cargarArray()">CargarArray</button>
  </div>
</template>

<style scoped></style>
