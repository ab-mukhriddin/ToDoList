<script setup>

defineProps({
    toDo: String,
    indexToDo: Number
})


defineEmits(['delet:toDo'])
</script>

<template>
    <div class="row ms-3 me-3 mt-2  align-items-center border rounded-2 bgToDo" >
        <div class="col-10 col-lg-11">
            <p class="m-0">{{ toDo }}</p>
        </div>
        <div class="col-2 col-lg-1 text-end ps-0 pt-2 pb-2 pe-3">
            <button @click="$emit('delet:toDo', indexToDo)" class="btn btn-primary m-0">
                <img class="icon" src="../assets/icons/trash3.svg" alt="Корзина" width="15">
            </button>
        </div>
    </div>
</template>

<style scoped>
.bgToDo {
    background-color: #cedfe5;
}
.btn-primary {
    background-color: rgb(30, 35, 162);
    border-color: rgb(30, 35, 162);
}
.icon {
  filter: invert(1);
}
</style>