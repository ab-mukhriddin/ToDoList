<script setup>
import { ref } from 'vue';


let toDo = ref()

const emit = defineEmits(['update:toDoList'])

function foo(){
    if (toDo.value != undefined && toDo.value != ""){
        emit('update:toDoList', toDo.value)
        toDo.value = ""
    }   
}

</script>
<template>
    <div class="row ms-3 me-3 mb-4">
        <div class="col-12 col-md-10 mb-3 p-0">
            <input
                v-model="toDo"
                class="form-control" 
                type="text" 
                placeholder="Write a to-do list"
                >
        </div>
        <div class="col-12 col-md-2 text-center text-md-end mb-3 p-0" >
            <button @click="foo()" class="btn btn-primary"><span class="p-3">Add</span></button>
        </div>
    </div>
</template>

<style scoped>
.btn-primary {
    background-color: rgb(62, 99, 203);
    border-color: rgb(62, 99, 203);
}
</style>