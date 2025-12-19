<template>
    <h1>Your ranking!</h1>
    <div style="display:flex">
        <div style="display:flex;flex-direction: column;gap:4px">
            <div v-for="result, index of results" :key="result"
                :class="{ first: index == 0, second: index == 1, third: index == 2 }"
                style="padding:4px 8px;border-radius: 8px;">
                {{ result }}
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
defineProps<{ results: string[] }>()
</script>

<style scoped>
.first {
    background: gold;
    font-weight: bold;
    font-size: 1.25rem;
}

.second {
    background: silver;
}

.third {
    background: brown;
    color: white;
}
</style>