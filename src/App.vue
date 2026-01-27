<template>
  <v-app>
    <v-main>
      <v-container class="py-6" style="max-width: 600px;">
        <EpcQrGenerator />
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import EpcQrGenerator from './components/EpcQrGenerator.vue'
</script>
