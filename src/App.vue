<script setup>
  import Counter from './components/Counter.vue';
</script>

<template>
  <main>
    <Counter />
  </main>
</template>

<style scoped>
  main {
      display: flex;
      justify-content: center; 
      align-items: center;    
      min-height: 100vh;      
      background-color: #f0f2f5;
      font-family: Arial, sans-serif;
    }
</style>
