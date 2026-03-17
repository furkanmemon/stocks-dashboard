<script setup>
// import TheWelcome from '../components/TheWelcome.vue'
import Search from '@/components/Search.vue'
</script>

<template>
  <main class="w-100 m-auto mx-auto bg-grey p-5">
    <div class="mt-5 mb-5">
      <h1 class="text-center">Stock Screener</h1>
    </div>
    <!-- <div class="badge rounded-pill bg-dark">hiiii</div> -->
    <!-- <TheWelcome /> -->
    <Search />
  </main>
</template>

<style scoped>
.bg-grey {
  background-color: lightgray;
}
</style>
