<script setup lang="ts">
import { onMounted, ref } from 'vue';
import data from './data.js'

const list = ref([])
const option1 = ref(null)
const option2 = ref(null)
const stop = ref(false)
let position = 0;
const comparison: Record<string, number> = {}

onMounted(() => {
  const originalList: string[] = [...data]
  const shuffledList = []
  while (originalList.length > 0) {
    console.log(originalList.length)
    shuffledList.push(originalList.splice(Math.floor(Math.random() * originalList.length), 1)[0])
  }
  list.value = shuffledList
  option1.value = list.value[0]
  option2.value = list.value[1]
})

function calculateHash(option1: string, option2: string): string {
  if (option1.localeCompare(option2)) {
    return option1 + '.' + option2
  }
  return option2 + '.' + option1
}

function choose(chosenOption: number): void {
  if (chosenOption === 1) {
    const betterOptionIndex = list.value.findIndex(e => e === option1.value)
    const worseOptionIndex = list.value.findIndex(e => e === option2.value)
    const worseOption = list.value.splice(worseOptionIndex, 1)[0]
    list.value.splice(betterOptionIndex + 1, 0, worseOption)
    comparison[calculateHash(option1.value, option2.value)] = 1
  }
  else {
    const betterOptionIndex = list.value.findIndex(e => e === option2.value)
    const worseOptionIndex = list.value.findIndex(e => e === option1.value)
    const worseOption = list.value.splice(worseOptionIndex, 1)[0]
    list.value.splice(betterOptionIndex, 0, worseOption)
    comparison[calculateHash(option1.value, option2.value)] = -1
  }
  const originalListPosition = position;
  console.log(comparison)

  do {
    position += 1;
    console.log(position)
    if (position >= list.value.length - 1) {
      position = 0;
    }
    option1.value = list.value[position]
    option2.value = list.value[position + 1]
    if (originalListPosition === position) {
      console.log('stop')
      stop.value = true
      comparisonAsTable()
      break;
    }
  } while (Object.keys(comparison).includes(calculateHash(option1.value, option2.value)));
}

function comparisonAsTable() {
  const comparisonArray = {}
  console.log(data)
  for (const i of data) {
    comparisonArray[i] = {}
    for (const j of data) {
      comparisonArray[i][j] = 0
    }
  }
  for (const comparisonEntry of Object.entries(comparison)) {
    const [entry1, entry2] = comparisonEntry[0].split('.')
    comparisonArray[entry1][entry2] = comparisonEntry[1]
    comparisonArray[entry2][entry1] = -comparisonEntry[1]
  }
  console.log(comparisonArray)
}

function choose1() {
  choose(1)
}

function choose2() {
  choose(2)
}
</script>

<template>
  <div style="display:flex;align-items: center;">
    <div style="overflow-y: scroll;height: 100vh;">
      <div v-for="entry in list" :key="entry">
        {{ entry }}
      </div>
    </div>
    <div style="display:flex;flex-direction: column;" v-show="!stop">
      <button input="button" @click='choose1' style="height: 100px;width:100px;">
        {{ option1 }}
      </button>
      <button input="button" @click='choose2' style="height: 100px;width:100px;">
        {{ option2 }}
      </button>
    </div>
  </div>
</template>

<style scoped></style>
