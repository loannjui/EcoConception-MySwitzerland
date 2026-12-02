<script setup>
import Navbar from "./components/General/Navbar.vue";
</script>

<template>
  <Navbar />
  <main
    ref="mainEl"
    class="container flex-column"
    :class="{ 'is-leaving': leaving }"
  >
    <RouterView />
  </main>
</template>
