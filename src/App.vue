<script setup lang="ts">
import { ref, type Ref } from 'vue';
import IntroPage from './pages/IntroPage.vue';
import RankerPage from './pages/RankerPage.vue';
import ResultsPage from './pages/ResultsPage.vue';

const page = ref('intro')
const data: Ref<string[]> = ref([])
let results: string[] = []

function dataCallback(list: string[]) {
  data.value = list
  page.value = 'ranker'
}

function goToResultsPage(list: string[]) {
  results = list
  page.value = 'result'
}
</script>

<template>
  <IntroPage v-if="page === 'intro'" @data="dataCallback" />
  <RankerPage v-if="page === 'ranker'" :data="data" @finish="goToResultsPage" />
  <ResultsPage v-if="page === 'result'" :results="results" />
</template>