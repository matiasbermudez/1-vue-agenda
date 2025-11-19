<script setup lang="ts">
import BotonBorrar from './BotonBorrar.vue';


type Contacto = {
    id: number;
    name:  string;
    phone: string;
    email: string;
    recompensa?: number;
}
defineProps<{listaDeContactos : Contacto[] }>();
const emit = defineEmits(["borrar-contacto" , "editar-contacto"]);

</script>
<template>
    <div class="w-full ">
        <table class=" table-fixed  border-2 border-blue-600 mt-4  w-full">
            <thead>
                <tr>
                    <th>Nombre</th>
                    <th>Teléfono</th>
                    <th>Email</th>
                    <th>Accion</th>
                </tr>
            </thead>
            <tbody class="text-center">
                <tr v-for="contacto in listaDeContactos" :key="contacto.id">
                    <td class="p-3 border-b-2">{{ contacto.name }}</td>
                    <td class="p-3 border-b-2">{{ contacto.phone }}</td>
                    <td class="p-3 border-b-2"> {{ contacto.email }} </td>
                    <td class="p-3 border-b-2 flex justify-center">
                        <button href="#" class="py-2 px-4 bg-blue-800 rounded-full" @click="emit('editar-contacto', contacto)"> Editar </button>
                        <BotonBorrar :id="contacto.id"
                                     @borrar-contacto="emit('borrar-contacto', $event)"/>
                    </td>
                </tr>
            </tbody>
        </table>
    </div>
</template>