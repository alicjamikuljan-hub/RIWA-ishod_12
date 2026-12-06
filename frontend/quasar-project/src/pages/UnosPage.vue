<template>
    <q-page class="q-pa-md">
        <q-input color="primary" v-model="ime" label="Ime"></q-input>
        <q-input color="primary" v-model="prezime" label="Prezime"></q-input>
        <q-btn flat @click="spremi()">Spremi</q-btn>

    </q-page>
</template>


<script setup>
import {ref}  from 'vue'

const ime = ref('')
const prezime = ref ('')


function spremi() {
    console.log('Ime: ', ime.value)
    console.log('Prezime: ', prezime.value)
    
}
</script>