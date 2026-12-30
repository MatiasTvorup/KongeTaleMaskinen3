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

let dataList = ref(new Array<dataListEntry>)

// **********************************************************************************************
function onWordInputChanged(inputWords: string, oldEntry: dataListEntry) {
  const currentIndex = dataList.value.findIndex((entry) => entry == oldEntry);
  if (currentIndex == -1) {
    // console.log("FUCK!");
    return;
  }

  const temp = dataList.value[currentIndex]!;
  dataList.value.splice(currentIndex, 1);

  inputWords = KT3Utils.cleanString(inputWords);
  let splitWords: Array<string> = inputWords.split(/[\s,]+/);

  let cleanWords: Array<string> = [];
  splitWords.forEach((word) => {
    if (word == "") return;
    if (word == " ") return;
    cleanWords.push(word);
  });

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

  dataList.value.push(temp);
}

// **********************************************************************************************
function onCutoffInputChanged(cutoffValue: number, oldEntry: dataListEntry) {
  const currentIndex = dataList.value.findIndex((entry) => entry == oldEntry);
  if (currentIndex == -1) {
    // console.log("FUCK!");
    return;
  }

  const temp = dataList.value[currentIndex]!;
  dataList.value.splice(currentIndex, 1);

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

  dataList.value.push(temp);
}

function countEntriesOver(cutoffValue: number, wordsToCount: Array<string>) {
  let over: number = 0;

  KT3Utils.wordTimeLine(wordsToCount).forEach((entry) => {
    if (entry > cutoffValue) {
      over++;
    }
  });
  return over;
}

function countEntriesUnder(cutoffValue: number, wordsToCount: Array<string>) {
  let under: number = 0;
  KT3Utils.wordTimeLine(wordsToCount).forEach((entry) => {
    if (entry < cutoffValue) {
      under++;
    }
  });
  return under;
}

// **********************************************************************************************
function sortDatalistByCertainty() {
  function compareDatalistEntry(a: dataListEntry, b: dataListEntry) {
    if (Math.max(a.countOver, a.countUnder) < Math.max(b.countOver, b.countUnder)) { return 1; }
    if (Math.max(a.countOver, a.countUnder) > Math.max(b.countOver, b.countUnder)) { return -1; }
    return 0;
  }

  dataList.value.sort(compareDatalistEntry);
}

interface initialDataPoint {
  words: Array<string>;
  cutoff: number;
}

let initialData = new Array<initialDataPoint>;
initialData.push({ words: ['danmark', 'danmarks'], cutoff: 5.5 });
initialData.push({ words: ['danmark', 'danmarks'], cutoff: 6.5 });
initialData.push({ words: ['Mary'], cutoff: 4.5 });
initialData.push({ words: ['Mary'], cutoff: 5.5 });
initialData.push({ words: ['tak', 'takke'], cutoff: 4.5 });
initialData.push({ words: ['Grønland', 'Grønlands'], cutoff: 3.5 });
initialData.push({ words: ['Verden'], cutoff: 2.5 });
initialData.push({ words: ['Europa'], cutoff: 2.5 });
initialData.push({ words: ['Familie', 'Familier'], cutoff: 2.5 });
initialData.push({ words: ['Færøerne'], cutoff: 1.5 });
initialData.push({ words: ['Kronprinsen'], cutoff: 1.5 });
initialData.push({ words: ['Nytårshilsen'], cutoff: 0.5 });

initialData.forEach((datapoint) => {
  const wordCountTimeLine = KT3Utils.wordTimeLine(datapoint.words);
  let entry: dataListEntry = {
    words: datapoint.words,
    cutoff: datapoint.cutoff,
    wordCountTimeLine: wordCountTimeLine,
    countOver: countEntriesOver(datapoint.cutoff, datapoint.words),
    countUnder: countEntriesUnder(datapoint.cutoff, datapoint.words),
  }

  dataList.value.push(entry);
})

sortDatalistByCertainty();

</script>


<template>
  <h1 class="flex bg-gray-300 justify-center font-bold underline">💂 KongeTaleMaskinen3 - 2026 Edition 💂</h1>
  <div class="grid grid-cols-1 lg:grid-cols-8 gap-4 bg-gray-300">

    <!-- <div class="sticky lg:col-span-3 my-3 ml-3">
      <Input v-for="value in dataList" :defaultValue="value.words" :cutoff="value.cutoff"
        @words-changed="onWordInputChanged($event, value)" @cutoff-changed="onCutoffInputChanged($event, value)" />
    </div> -->

    <div class="mx-3 lg:col-span-8">
      <Graph v-for="value in dataList" :words="value.words" :cutoff="value.cutoff"
        :word-count-timeline="value.wordCountTimeLine" :count-over="value.countOver" :count-under="value.countUnder" />
    </div>

  </div>
</template>

<style scoped></style>
