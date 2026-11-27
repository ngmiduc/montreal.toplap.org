<template>
  <div ref="canvasHost" class="sketch-host overflow-hidden"></div>
</template>

<script setup>
import { onBeforeUnmount, onMounted, ref } from "vue"
import P5 from "p5"
import sketch from "./P5.Guillaime.js"

const canvasHost = ref(null)
let instance

onMounted(() => {
  instance = new P5(sketch, canvasHost.value)
})

onBeforeUnmount(() => {
  instance?.remove()
})
</script>
