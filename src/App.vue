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
  let splitWords: Array<string> = inputWords.split(/[\s,]+/);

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
dataList.value.set(++id, { words: ['Mary'], cutoff: 5.5 });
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
  <h1 class="flex bg-gray-300 justify-center font-bold underline">💂 KongeTaleMaskinen3 - 2026 Edition 💂</h1>
  <div class="grid grid-cols-1 lg:grid-cols-8 gap-4 bg-gray-300">

    <!-- <div>
      <Button @click="onMore">More</Button>
      <Button @click="onLess">Less</Button>
    </div> -->

    <div class="sticky lg:col-span-3 my-3 ml-3">
      <Input v-for="[key, value] in dataList" :defaultValue="value.words" :cutoff="value.cutoff"
        @words-changed="onWordInputChanged($event, key)" @cutoff-changed="onCutoffInputChanged($event, key)" />
    </div>




    <div class="mr-3 lg:col-span-5">
      <Graph v-for="[key, value] in dataList" :key="key" :words="value.words" :cutoff="value.cutoff" />
    </div>




  </div>
</template>

<style scoped></style>
