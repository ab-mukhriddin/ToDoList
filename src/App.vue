<script setup>
import InputRow from './components/InputRow.vue';
import ListRow from './components/ListRow.vue';
import { ref } from 'vue';

let bars = ref([])

function foo(data){
    bars.value.splice(0,0,data);
}

function bar(data){
    bars.value.splice(data, 1)
}

</script>

<template>
    <div class="container-fluid bg-primary bg-primary">
        <div class="row vh-100 align-items-center justify-content-center ">
            <div class="col-12 col-md-8 col-lg-6">
                <div class="card" >
                    <InputRow @update:to-do-list="foo"/>
                    <ListRow 
                        v-for="(value, index) in bars" 
                        :index-to-do="index" 
                        :to-do="value" 
                        @delet:to-do="bar" />
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>

</style>
