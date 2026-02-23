<script setup>


defineProps({
    toDo: String,
    indexToDo: Number
})


defineEmits(['delet:toDo'])
</script>

<template>
    <div class="row m-3 align-items-center border rounded-2" >
        <div class="col-10 ">
            <p class="m-0">{{ toDo }}</p>
        </div>
        <div class="col-2 text-md-end p-2">
            <button @click="$emit('delet:toDo', indexToDo)" class="btn btn-primary m-0"> 
                <img src="../assets/icons/trash3.svg" alt="Корзина" width="15">
            </button>
        </div>
    </div>
</template>

<style scoped>

</style>