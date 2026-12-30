<script setup lang="ts">
import { ref } from 'vue'

import Graph from "./Graph.vue";
import Input from "./Input.vue"
import KT3Utils from './KT3Utils';

import style from './style.css'

interface dataListEntry {
  words: Array<string>,
  cutoff: number,
  wordCountTimeLine: Array<number>,
  countOver: number,
  countUnder: number
}

let dataList = ref(new Map<number, dataListEntry>)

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
  temp.wordCountTimeLine = KT3Utils.wordTimeLine(temp.words);

  let over: number = 0;
  let under: number = 0;
  temp.wordCountTimeLine.forEach((count) => {
    if (count > temp.cutoff) {
      over++;
    }
    if (count < temp.cutoff) {
      under++;
    }
  });

  temp.countOver = over;
  temp.countUnder = under;

  dataList.value.set(index, temp);
}

function onCutoffInputChanged(cutoffValue: number, index: number) {
  if (!dataList.value.has(index)) return;
  const temp = dataList.value.get(index)!;
  temp.cutoff = cutoffValue;

  let over: number = 0;
  let under: number = 0;
  temp.wordCountTimeLine.forEach((count) => {
    if (count > temp.cutoff) {
      over++;
    }
    if (count < temp.cutoff) {
      under++;
    }
  });
  temp.countOver = over;
  temp.countUnder = under;

  dataList.value.set(index, temp);
}

function sortDatalistByCertainty() {
  function compareDatalistEntry(a: dataListEntry, b: dataListEntry) {
    if (Math.max(a.countOver, a.countUnder) < Math.max(b.countOver, b.countUnder)) { return -1; }
    if (Math.max(a.countOver, a.countUnder) > Math.max(b.countOver, b.countUnder)) { return 1; }
    return 0;
  }

  dataList.sort(compareDatalistEntry);
}

let id: number = 0;

dataList.value.set(++id, { words: ['danmark', 'danmarks'], cutoff: 5.5, wordCountTimeLine: KT3Utils.wordTimeLine(['danmark', 'danmarks']), countOver: 1, countUnder: 1 });
dataList.value.set(++id, { words: ['danmark', 'danmarks'], cutoff: 6.5, wordCountTimeLine: KT3Utils.wordTimeLine(['danmark', 'danmarks']), countOver: 1, countUnder: 1 });
dataList.value.set(++id, { words: ['Mary'], cutoff: 4.5, wordCountTimeLine: KT3Utils.wordTimeLine(['Mary']), countOver: 1, countUnder: 1 });
dataList.value.set(++id, { words: ['Mary'], cutoff: 5.5, wordCountTimeLine: KT3Utils.wordTimeLine(['Mary']), countOver: 1, countUnder: 1 });
dataList.value.set(++id, { words: ['tak', 'takke'], cutoff: 4.5, wordCountTimeLine: KT3Utils.wordTimeLine(['tak', 'takke']), countOver: 1, countUnder: 1 });
dataList.value.set(++id, { words: ['Grønland', 'Grønlands'], cutoff: 3.5, wordCountTimeLine: KT3Utils.wordTimeLine(['Grønland', 'Grønlands']), countOver: 1, countUnder: 1 });
dataList.value.set(++id, { words: ['Verden'], cutoff: 2.5, wordCountTimeLine: KT3Utils.wordTimeLine(['Verden']), countOver: 1, countUnder: 1 });
dataList.value.set(++id, { words: ['Verden'], cutoff: 2.5, wordCountTimeLine: KT3Utils.wordTimeLine(['Verden']), countOver: 1, countUnder: 1 });
dataList.value.set(++id, { words: ['Europa'], cutoff: 2.5, wordCountTimeLine: KT3Utils.wordTimeLine(['Europa']), countOver: 1, countUnder: 1 });
dataList.value.set(++id, { words: ['Familie', 'Familier'], cutoff: 2.5, wordCountTimeLine: KT3Utils.wordTimeLine(['Familie', 'Familier']), countOver: 1, countUnder: 1 });
dataList.value.set(++id, { words: ['Færøerne'], cutoff: 1.5, wordCountTimeLine: KT3Utils.wordTimeLine(['Færøerne']), countOver: 1, countUnder: 1 });
dataList.value.set(++id, { words: ['Kronprinsen'], cutoff: 1.5, wordCountTimeLine: KT3Utils.wordTimeLine(['Kronprinsen']), countOver: 1, countUnder: 1 });
dataList.value.set(++id, { words: ['Nytårshilsen'], cutoff: 0.5, wordCountTimeLine: KT3Utils.wordTimeLine(['Nytårshilsen']), countOver: 1, countUnder: 1 });

onWordInputChanged("danmark, danmarks", 1)
onWordInputChanged("danmark, danmarks", 2)
onWordInputChanged("Mary", 3)
onWordInputChanged("Mary", 4)
onWordInputChanged("tak, takke", 5)
onWordInputChanged("grønland, grønlands", 6)
onWordInputChanged("verden", 7)
onWordInputChanged("verden", 8)
onWordInputChanged("europa", 9)
onWordInputChanged("familie, familier", 10)
onWordInputChanged("færøerne", 11)
onWordInputChanged("kronprinsen", 12)
onWordInputChanged("nytårshilsen", 13)

</script>


<template>
  <h1 class="flex bg-gray-300 justify-center font-bold underline">💂 KongeTaleMaskinen3 - 2026 Edition 💂</h1>
  <div class="grid grid-cols-1 lg:grid-cols-8 gap-4 bg-gray-300">

    <div class="sticky lg:col-span-3 my-3 ml-3">
      <Input v-for="[key, value] in dataList" :defaultValue="value.words" :cutoff="value.cutoff"
        @words-changed="onWordInputChanged($event, key)" @cutoff-changed="onCutoffInputChanged($event, key)" />
    </div>

    <div class="mr-3 lg:col-span-5">
      <Graph v-for="[key, value] in dataList" :key="key" :words="value.words" :cutoff="value.cutoff"
        :word-count-timeline="value.wordCountTimeLine" :count-over="value.countOver" :count-under="value.countUnder" />
    </div>

  </div>
</template>

<style scoped></style>
