<script setup lang="ts">
import { onMounted, ref, type Ref } from 'vue';

const props = defineProps<{
    data: string[]
}>()

const list: Ref<string[]> = ref([])
const option1: Ref<string> = ref('')
const option2: Ref<string> = ref('')
const stop = ref(false)

const emit = defineEmits(['finish'])

let position = 0;
const comparison: Record<string, number> = {}

onMounted(() => {
    list.value = props.data
    if (!list.value[0] || !list.value[1]) {
        return
    }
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
        if (!worseOption) {
            return
        }
        list.value.splice(betterOptionIndex + 1, 0, worseOption)
        comparison[calculateHash(option1.value, option2.value)] = 1
    }
    else {
        const betterOptionIndex = list.value.findIndex(e => e === option2.value)
        const worseOptionIndex = list.value.findIndex(e => e === option1.value)
        const worseOption = list.value.splice(worseOptionIndex, 1)[0]
        if (!worseOption) {
            return
        }
        list.value.splice(betterOptionIndex, 0, worseOption)
        comparison[calculateHash(option1.value, option2.value)] = -1
    }
    const originalListPosition = position;

    do {
        position += 1;
        if (position >= list.value.length - 1) {
            position = 0;
        }
        const value1 = list.value[position]
        const value2 = list.value[position + 1]
        if (!value1 || !value2) {
            return
        }
        option1.value = value1
        option2.value = value2
        if (originalListPosition === position) {
            stop.value = true
            emit('finish', list.value)
            break;

        }
    } while (Object.keys(comparison).includes(calculateHash(option1.value, option2.value)));
}

/* function comparisonAsTable() {
    const comparisonArray = {}
    for (const i of list.value) {
        comparisonArray[i] = {}
        for (const j of list.value) {
            comparisonArray[i][j] = 0
        }
    }
    for (const comparisonEntry of Object.entries(comparison)) {
        const [entry1, entry2] = comparisonEntry[0].split('.')
        comparisonArray[entry1][entry2] = comparisonEntry[1]
        comparisonArray[entry2][entry1] = -comparisonEntry[1]
    }
} */

function choose1() {
    choose(1)
}

function choose2() {
    choose(2)
}
</script>

<template>
    <div style="display:flex;align-items: center;">
        <div style="overflow-y: auto" class="card">
            <div v-for="entry in list" :key="entry">
                {{ entry }}
            </div>
        </div>
        <div class="card" style="display:flex;flex-direction: column;align-items: center;padding:4px 8px;"
            v-show="!stop">
            <button class="button" input="button" @click='choose1'>
                {{ option1 }}
            </button>
            <span>OR</span>
            <button class="button" input="button" @click='choose2'>
                {{ option2 }}
            </button>
        </div>
    </div>
</template>

<style scoped>
.card {
    border: 1px solid black;
    border-radius: 4px;
    padding: 4px;
    margin: 4px;
}

.button {
    padding: 16px;
    margin: 4px;
    cursor: pointer;
    width: 100%;
}
</style>