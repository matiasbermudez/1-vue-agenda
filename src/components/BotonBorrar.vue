<script setup lang="ts">
import { ref } from 'vue';

type Props = {
  id: number;
}
const props = defineProps<Props>();
const mostrarConfirmacion = (ref(false) as unknown) as boolean;

const emit = defineEmits<{
  (e: 'borrar-contacto', id: number): void
}>()
const borrarContacto = () => {
   console.log('Contacto borrado' , props.id);
  emit('borrar-contacto', props.id);
}
</script>



<template>
    <div v-if="!mostrarConfirmacion">
        <button href="#" class="py-2 px-4 bg-red-800 rounded-full" @click="mostrarConfirmacion = true">
            Borrar
        </button>
    </div>
    <div v-else>
        <button 
          class="py-2 px-4 bg-green-800 rounded-full"
          @click="borrarContacto()"
        >
        Si</button>
        <button 
          class="py-2 px-4 bg-red-800 rounded-full"
          @click="mostrarConfirmacion = false"
         >
            No
        </button>
    </div>
</template>

