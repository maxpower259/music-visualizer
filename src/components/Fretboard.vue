<script setup lang="ts">
import { computed, ref } from 'vue'

interface Props {
  tuning: number[],
  frCount: number,
  toneMode: "absolute" | "relative",
  scale: number[],
  root: number
}

const { tuning, frCount, toneMode, scale, root } = defineProps<Props>()

const margin = 50
const strDist = 40
const frDist = 70
const posSize = 35
const marginX = margin
const marginY = margin

const strCount = computed(() => tuning.length)

const strsY = computed(() =>
  Array
    .from(Array(strCount.value).keys())
    .map(i => fbStartY + strDist * i))
const frWiresX = computed(() =>
  Array
    .from(Array(frCount).keys())
    .map(i => fbStartX + frDist * i))
const frPositionsX = computed(() =>
  frWiresX
    .value
    .map(x => x - frDist/2)
    .map(x => x < marginX ? marginX : x))

const sizeX = computed(() => marginX*2 + (frCount-1) * frDist)
const sizeY = computed(() => marginY*2 + (strCount.value-1) * strDist)

const fbSizeX = computed(() => frDist * (frCount-1))
const fbSizeY = computed(() => strDist * (strCount.value-1))

const fbStartX = marginX
const fbStartY = marginY
const fbEndX = computed(() => fbSizeX.value + marginX)
const fbEndY = computed(() => fbSizeY.value + marginY)

const tonePositions = computed(() =>
  tuning.map(
    (openStrNote: number) =>
      Array.from(Array(frCount).keys())
           .map(offset => (openStrNote + offset) % 12)))
const positions = computed(() =>
  tonePositions.value.map(
    (str: number[], y: number) =>
      str.map((note, x) => { 
        return { 
          x: frPositionsX.value[x],
          y: strsY.value[y], note
        } })))

const toneMapAbs = new Map([
  [0, "C"],
  [1, "C#"],
  [2, "D"],
  [3, "D#"],
  [4, "E"],
  [5, "F"],
  [6, "F#"],
  [7, "G"],
  [8, "G#"],
  [9, "A"],
  [10, "A#"],
  [11,"B"]
])

const toneMapRel = new Map([
  [0, "1"],
  [1, "b2"],
  [2, "2"],
  [3, "b3"],
  [4, "3"],
  [5, "4"],
  [6, "A4/d5"],
  [7, "5"],
  [8, "m6"],
  [9, "6"],
  [10, "b7"],
  [11, "7"]
])
</script>

<template>
  <div id="svg-container">
    <svg xmlns="http://www.w3.org/2000/svg"
      xmlns:xlink="http://www.w3.org/1999/xlink"
      version="1.1" baseProfile="full"
      preserveAspectRatio="xMidYMin"
      :viewBox="`0 0 ${sizeX} ${sizeY}`">
      <title>Fretboard</title>
      <line v-for="s in strsY" :x1="fbStartX" :x2="fbEndX" :y1="s" :y2="s" stroke="black" />
      <line v-for="f in frWiresX" :x1="f" :x2="f" :y1="fbStartY" :y2="fbEndY" stroke="black" />
      <template v-for="strPositions in positions">
        <template v-for="p in strPositions">
          <g :visibility="scale.includes((p.note + 12 - root) % 12) ? 'visible' : 'hidden'">
            <circle v-if="p.note != root"
                    :class="`note-${ p.note } ${ p.note == root ? 'root' : '' }`"
                    :cx="p.x"
                    :cy="p.y"
                    :r="posSize/2"
                    stroke="black"
                    fill="white" />
            <rect v-if="p.note == root"
                  :class="`note-${ p.note } ${ p.note == root ? 'root' : '' }`"
                  :x="p.x - posSize/2"
                  :y="p.y - posSize/2"
                  :width="posSize"
                  :height="posSize"
                  stroke="black"
                  fill="white" />
            <text :x="p.x"
                  :y="p.y">
              {{ toneMode == "absolute" ? toneMapAbs.get(p.note) : toneMapRel.get((p.note + 12 - root) % 12) }}
            </text>
          </g>
        </template>
      </template>
    </svg>
  </div>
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