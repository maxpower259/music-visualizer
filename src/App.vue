<script setup lang="ts">
import { computed, ref } from 'vue';
import Fretboard from './components/Fretboard.vue';

const scaleMajor : number[] = [0, 2, 4, 5, 7, 9, 11] as const
const scaleNaturalMinor : number[] = [0, 2, 3, 5, 7, 8, 10] as const
const scaleMajorPentatonic : number[] = [0, 2, 4, 7, 9] as const
const scaleMinorPentatonic : number[] = [0, 3, 5, 7, 10] as const
const scaleBlues : number[] = [0, 3, 5, 6, 7, 10] as const

const tuning = ref([4, 11, 7, 2, 9, 4])
const frCount = ref(15)
const toneMode = ref<"absolute" | "relative">("absolute")
const scale = ref<number[]>(scaleMajor)
const root = ref(0)
</script>

<template>
  <h1>Music Visualizer</h1>
  <p>
    This is the fretboard:
  </p>

  <div class="parameters">
    <select v-model="toneMode">
      <option>absolute</option>
      <option>relative</option>
    </select>

    <select v-model="scale">
      <option :value="scaleMajor">Major</option>
      <option :value="scaleNaturalMinor">Natural Minor</option>
      <option :value="scaleMajorPentatonic">Major Pentatonic</option>
      <option :value="scaleMinorPentatonic">Minor Pentatonic</option>
      <option :value="scaleBlues">Blues</option>
    </select>

    <select v-model="root">
      <option :value="0">C</option>
      <option :value="1">Db</option>
      <option :value="2">D</option>
      <option :value="3">Eb</option>
      <option :value="4">E</option>
      <option :value="5">F</option>
      <option :value="6">Gb</option>
      <option :value="7">G</option>
      <option :value="8">Ab</option>
      <option :value="9">A</option>
      <option :value="10">Bb</option>
      <option :value="11">B</option>
    </select>
  </div>
  <Fretboard :fr-count="frCount"
             :root="root"
             :scale="scale"
             :tuning="tuning"
             :tone-mode="toneMode" />
</template>

<style scoped>
#svg-container {
  position: relative; width: 1200px; height: 400px;
  align-items: center;
  display: flex;
}

svg {
  display: block;
  margin: 0 auto;
}

text {
  text-anchor: middle;
  dominant-baseline: middle;
  font-size: small;
}

rect {
  transform-origin: "50% 50%"
}

.root {
  fill: rgb(157, 157, 240);
}
</style>
