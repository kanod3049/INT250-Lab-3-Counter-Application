<script setup>
    import { ref } from 'vue';

    const count = ref(0);
    const step = ref();

    function increment() {
        count.value += step.value;
    }

    function decrement() {
        count.value -= step.value;
    }

    function reset() {
        count.value = 0;
    }
</script>

<template>
    <div class="card">
        <h1>Counter App</h1>
        <p>Click buttons to change the number</p>
        
        <div class="count">{{ count }}</div>

        <div class="row">
            <button class="btn inc " @click="increment"> + Increase</button>
            <button class="btn dec " @click="decrement"> - Decrease</button>
        </div>

        <div class="row">
            <button class="btn reset" @click="reset">Reset</button>
        </div>

        <div class="hint">
            Step : <input type="number" min="1" v-model.number="step">
        </div>
    </div>
</template>

<style scoped>
    .card {
        width: min(480px, 92vw);
        background-color: white;
        border-radius: 16px;
        padding: 24px;
        box-shadow: 0 8px 30px rgb(0,0,0,0.08);
    }

    h1 {
        margin: 0 0 6px;
        text-align: center;
        font-size: 36px;
    }
</style>