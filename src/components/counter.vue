<script setup>
    import { ref, computed } from 'vue';

    const count = ref(0);
    const step = ref(1);
    const previousCount = ref(null);

    const min = 0;
    const max = 100;

    function updateCount(newValue) {
        previousCount.value = count.value;

        if (newValue > max) {
            count.value = max;
        } else if (newValue < min) {
            count.value = min;
        } else {
            count.value = newValue;
        }
    }

    function increment() {
        updateCount(count.value + step.value);
    }

    function decrement() {
        updateCount(count.value - step.value);
    }

    function reset() {
        updateCount(0);
    }

    function undo() {
        if (previousCount.value !== null) {
            count.value = previousCount.value;
            previousCount.value = null;
        }
    }
    
    const isMin = computed(() => count.value <= min);
    const canUndo = computed(() => previousCount.value !== null);
</script>

<template>
    <div class="wrapper">
        <div class="card">
            <h1 class="title">Counter App</h1>
            <p class="subtitle">Click buttons to control the number</p>
            
            <div class="display-area">
                <div class="count" :class="{ 'at-limit': count === min || count === max }">
                    {{ count }}
                </div>
                <div class="limit-label" v-if="count === max">MAX Reached!</div>
                <div class="limit-label" v-if="count === min">MIN Reached!</div>
            </div>

            <div class="controls">
                <div class="row main-actions">
                    <button class="btn inc" @click="increment">
                        <span class="icon">+</span> Increase
                    </button>
                    <button class="btn dec" @click="decrement" :disabled="isMin">
                        <span class="icon">-</span> Decrease
                    </button>
                </div>

                <div class="row secondary-actions">
                    <button class="btn reset" @click="reset">
                        Reset
                    </button>
                    <button class="btn undo" @click="undo" :disabled="!canUndo">
                        Undo
                    </button>
                </div>
            </div>

            <div class="hint-box">
                <label for="step-input">Step Value:</label>
                <input id="step-input" type="number" min="1" v-model.number="step" class="step-input">
            </div>
        </div>
    </div>
</template>

<style scoped>
    .wrapper {
        font-family: 'Inter', 'Segoe UI', sans-serif;
        display: flex;
        justify-content: center;
        padding: 20px;
    }

    .card {
        width: 100%;
        max-width: 420px;
        background: #ffffff;
        border-radius: 24px;
        padding: 32px;
        box-shadow: 0 20px 60px rgba(0, 0, 0, 0.1);
        text-align: center;
        transition: transform 0.3s ease;
    }

    .card:hover {
        transform: translateY(-5px);
    }

    .title {
        margin: 0;
        font-size: 28px;
        font-weight: 800;
        background: linear-gradient(135deg, #66eaa1 0%, #4b69a2 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
    }

    .subtitle {
        color: #8898aa;
        font-size: 14px;
        margin-top: 8px;
        margin-bottom: 24px;
    }

    .display-area {
        background: #f8f9fe;
        border-radius: 16px;
        padding: 20px;
        margin-bottom: 24px;
        position: relative;
    }

    .count {
        font-size: 80px;
        font-weight: 900;
        color: #32325d;
        line-height: 1;
        transition: color 0.3s;
    }

    .count.at-limit {
        color: #ff5252;
    }

    .limit-label {
        font-size: 12px;
        color: #ff5252;
        font-weight: bold;
        text-transform: uppercase;
        margin-top: 5px;
        letter-spacing: 1px;
    }

    .row {
        display: flex;
        gap: 12px;
        justify-content: center;
        margin-bottom: 12px;
    }

    .btn {
        border: none;
        border-radius: 12px;
        padding: 12px 24px;
        font-size: 16px;
        font-weight: 600;
        cursor: pointer;
        transition: all 0.2s ease;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
        flex: 1;
        box-shadow: 0 4px 6px rgba(50, 50, 93, 0.11), 0 1px 3px rgba(0, 0, 0, 0.08);
    }

    .btn:active {
        transform: scale(0.96);
    }

    .btn:disabled {
        background-color: #e9ecef;
        color: #adb5bd;
        cursor: not-allowed;
        box-shadow: none;
        transform: none;
    }

    .inc {
        background: linear-gradient(87deg, #5e72e4 0%, #825ee4 100%);
        color: white;
    }
    .inc:hover:not(:disabled) {
        box-shadow: 0 7px 14px rgba(50, 50, 93, 0.1), 0 3px 6px rgba(0, 0, 0, 0.08);
        filter: brightness(110%);
    }

    .dec {
        background: linear-gradient(87deg, #f5365c 0%, #f56036 100%);
        color: white;
    }
    .dec:hover:not(:disabled) {
        box-shadow: 0 7px 14px rgba(50, 50, 93, 0.1), 0 3px 6px rgba(0, 0, 0, 0.08);
        filter: brightness(110%);
    }

    .secondary-actions .btn {
        background: #fff;
        color: #525f7f;
        border: 1px solid #dee2e6;
        font-size: 14px;
        padding: 10px 16px;
    }
    .secondary-actions .btn:hover:not(:disabled) {
        background-color: #f6f9fc;
        border-color: #ced4da;
    }

    .hint-box {
        margin-top: 24px;
        padding-top: 20px;
        border-top: 1px solid #e9ecef;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 10px;
        color: #525f7f;
        font-weight: 500;
    }

    .step-input {
        width: 60px;
        padding: 8px;
        border: 1px solid #dee2e6;
        border-radius: 8px;
        text-align: center;
        font-weight: bold;
        color: #32325d;
        outline: none;
        transition: border-color 0.2s;
    }

    .step-input:focus {
        border-color: #5e72e4;
        box-shadow: 0 0 0 3px rgba(94, 114, 228, 0.1);
    }
</style>