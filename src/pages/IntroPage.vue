<script setup lang="ts">

const emit = defineEmits(['data'])

function loadList(event: Event) {
    const target = event.target as HTMLInputElement
    if (!event || !target || !target.files) {
        return
    }
    const file = target.files[0]
    if (!file) {
        return
    }
    const reader = new FileReader()
    reader.readAsText(file, `UTF-8`);
    reader.onload = function ({ target }) {
        if (!target) {
            return
        }
        const rawData: string = (target.result as string);
        if (!rawData) {
            return
        }
        const list: string[] = rawData.split(/\r+\n/)
        const shuffledList: string[] = []
        while (list.length > 0) {
            const randomEntry = list.splice(Math.floor(Math.random() * list.length), 1)[0] ?? null
            if (randomEntry === null) {
                return
            }
            shuffledList.push(randomEntry)
        }
        emit('data', shuffledList)
    }
    reader.onerror = function () {
        console.error('Error when reading file')
    }
}

</script>

<template>
    <div>
        <h1>
            List ranker
        </h1>
        <p>
            Upload a list of things you want to rank per your preference and this tool will help you sort them by doing
            binary comparisons.
        </p>
        <p class="small">
            List must be a line-break separated text file
        </p>
        <input type="file" @change="(event) => loadList(event)" />
    </div>
</template>