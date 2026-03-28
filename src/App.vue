<script setup>
import { RouterView } from "vue-router";
import FooterComponent from "./components/FooterComponent.vue";
import HeaderComponent from "./components/HeaderComponent.vue";
</script>

<template>
  <div class="app">
    <HeaderComponent />
    <RouterView />
    <FooterComponent />
  </div>
</template>
<style scoped>
.app {
  display: flex;
  flex-direction: column;
  /* height: 100vh; */
  /* overflow: hidden; */
  width: 100%;
  position: relative;
}
</style>
