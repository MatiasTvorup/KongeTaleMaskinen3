<script setup lang="ts">
import { ref } from 'vue'

import Graph from "./Graph.vue";
import Input from "./Input.vue"
import KT3Utils from './KT3Utils';

import style from './style.css'

let count = ref(1);

let dataList = ref(new Map<number, {
  words: Array<string>,
  cutoff: number
}>)


function onMore() {
  count.value++;
  dataList.value.set(count.value, { words: [], cutoff: 0 });
}

function onLess() {
  if (count.value <= 1) return;
  dataList.value.delete(count.value);
  count.value--;
}

function onWordInputChanged(inputWords: string, index: number) {
  if (!dataList.value.has(index)) return;

  inputWords = KT3Utils.cleanString(inputWords);
  let splitWords: Array<string> = inputWords.split(" ");

  let cleanWords: Array<string> = [];
  splitWords.forEach((word) => {
    if (word == "") return;
    if (word == " ") return;
    cleanWords.push(word);
  });

  const temp = dataList.value.get(index)!;
  temp.words = cleanWords;
  dataList.value.set(index, temp);
}

function onCutoffInputChanged(cutoffValue: number, index: number) {
  if (!dataList.value.has(index)) return;
  const temp = dataList.value.get(index)!;
  temp.cutoff = cutoffValue;
  dataList.value.set(index, temp);
}

let id: number = 0;

dataList.value.set(++id, { words: ['danmark', 'danmarks'], cutoff: 5.5 });
dataList.value.set(++id, { words: ['danmark', 'danmarks'], cutoff: 6.5 });
dataList.value.set(++id, { words: ['Mary'], cutoff: 4.5 });
dataList.value.set(++id, { words: ['tak', 'takke'], cutoff: 4.5 });
dataList.value.set(++id, { words: ['Grønland', 'Grønlands'], cutoff: 3.5 });
dataList.value.set(++id, { words: ['Verden'], cutoff: 2.5 });
dataList.value.set(++id, { words: ['Europa'], cutoff: 2.5 });
dataList.value.set(++id, { words: ['Familie', 'Familier'], cutoff: 2.5 });
dataList.value.set(++id, { words: ['Færøerne'], cutoff: 1.5 });
dataList.value.set(++id, { words: ['Kronprinsen'], cutoff: 1.5 });
dataList.value.set(++id, { words: ['Nytårshilsen'], cutoff: 0.5 });

</script>


<template>
  <div class="flex flex-col min-h-screen justify-center items-center bg-gray-300">

    <h1 class="font-bold underline">💂 KongeTaleMaskinen3 - 2026 Edition 💂</h1>

    <!-- <div>
      <Button @click="onMore">More</Button>
      <Button @click="onLess">Less</Button>
    </div> -->

    <!-- <Input v-for="[key, value] in dataList" :defaultValue="value.words" :cutoff="value.cutoff"
      @words-changed="onWordInputChanged($event, key)" @cutoff-changed="onCutoffInputChanged($event, key)" />-->

    <Graph v-for="[key, value] in dataList" :key="key" :words="value.words" :cutoff="value.cutoff" />
  </div>
</template>

<style scoped></style>
