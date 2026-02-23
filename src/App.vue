<script setup>
import InputRow from './components/InputRow.vue';
import ListRow from './components/ListRow.vue';

</script>

<template>
    <div class="container-fluid">
        <div class="row vh-100 align-items-center justify-content-center bg-primary">
            <div class="col-12 col-md-8 col-lg-6">
                <div class="card" >
                    <InputRow />
                    <ListRow />
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
</style>
