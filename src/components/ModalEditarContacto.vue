<script setup lang="ts">
import { ref } from "vue";

const props = defineProps({
  contacto: Object
});

const emit = defineEmits(["guardar", "cerrar"]);

const editado = ref({ ...props.contacto });

function guardar() {
  emit("guardar", editado.value);
}

function cerrar() {
  emit("cerrar");
}
</script>

<template>
  <div class="fixed inset-0 bg-black/60 flex items-center justify-center">
    <div class="bg-gray-900 p-6 rounded-xl w-[500px] shadow-xl border border-blue-600">
      <h2 class="text-xl mb-4 font-bold">Editar contacto</h2>

      <label class="block mb-2">Nombre</label>
      <input v-model="editado.name" class="w-full p-2 mb-4 bg-black border border-gray-400" />

      <label class="block mb-2">Teléfono</label>
      <input v-model="editado.phone" class="w-full p-2 mb-4 bg-black border border-gray-400" />

      <label class="block mb-2">Email</label>
      <input v-model="editado.email" class="w-full p-2 mb-4 bg-black border border-gray-400" />

      <div class="flex justify-end gap-4 mt-4">
        <button @click="cerrar" class="px-4 py-2 bg-gray-700 rounded">Cancelar</button>
        <button @click="guardar" class="px-4 py-2 bg-blue-600 rounded">Guardar</button>
      </div>
    </div>
  </div>
</template>