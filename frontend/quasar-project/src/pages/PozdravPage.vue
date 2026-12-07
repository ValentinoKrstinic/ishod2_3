<template>
  <q-page padding>
    <q-input filled v-model="ime" label="Ime" />
    <q-card-section>
      <q-card class="my-card"></q-card>
      <div class="text-h6">Our Changing Planet</div>
      <div class="text-subtitle2">by John Doe</div>
    </q-card-section>
    <q-btn color="primary" label="Pozdrav" @click = "pozdrav"/>
  </q-page>
</template>

<script setup>
import { ref } from "vue";

const komponenta = ref ("");

function pozdrav () {
  komponenta=komponenta.value
  
};
</script>
