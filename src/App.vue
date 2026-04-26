<script setup lang="ts">
import { reactive, ref, useTemplateRef } from "vue";

const counter = reactive({ targetValue: 0, currentValue: 0 });
const startValueInput = useTemplateRef("start-value-input");
const endValueInput = useTemplateRef("end-value-input");
const animationTimeInput = useTemplateRef("animation-time-input");
const animationIntervalRef = ref(NaN);

function animate() {
  const startNumber = parseInt(startValueInput.value!.value);
  const endNumber = parseInt(endValueInput.value!.value);
  const animationTime = parseInt(animationTimeInput.value!.value) * 1000;

  counter.currentValue = startNumber;
  counter.targetValue = endNumber;

  // Stop current animation
  if (!isNaN(animationIntervalRef.value)) {
    clearInterval(animationIntervalRef.value);
    console.timeEnd("animation");
  }

  // Calculate animation delay
  const distance = endNumber - startNumber;
  const interval = 10;
  const numberOfSteps = animationTime / interval;
  const delta = distance / numberOfSteps;

  console.table({
    animationTime,
    distance,
    interval,
    numberOfSteps,
    delta,
  });

  const isCountingUp = delta > 0;

  animationIntervalRef.value = setInterval(() => {
    counter.currentValue = counter.currentValue + delta;

    if (
      isCountingUp
        ? counter.currentValue >= counter.targetValue
        : counter.currentValue <= counter.targetValue
    ) {
      counter.currentValue = counter.targetValue;
      clearInterval(animationIntervalRef.value);
      console.timeEnd("animation");
    }
  }, interval);
  console.time("animation");
}
</script>

<template>
  <h1 class="counter">{{ Math.round(counter.currentValue) }}</h1>
  <div class="controls">
    <div>
      Start value
      <input ref="start-value-input" type="number" value="0" />
    </div>
    <div>
      End value
      <input ref="end-value-input" type="number" value="100" />
    </div>
    <div>
      Animation time
      <input ref="animation-time-input" type="number" value="1" />
    </div>
    <button @click="animate">Animate</button>
  </div>
</template>

<style scoped>
.counter {
  grid-column: 1 / span 2;
  text-align: center;
  font-size: 20rem;
  width: 100%;
  color: #ddd;
}

.controls {
  * {
    display: inline;
    margin: 0 1rem;
  }
}
</style>
