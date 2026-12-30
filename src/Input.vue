<script setup lang="ts">
import { ref, watchEffect } from 'vue'

let props = defineProps(
    {
        defaultValue: { type: Array<String> },
        cutoff: { type: Number }
    }
);

const emit = defineEmits(['wordsChanged', 'cutoffChanged'])

function wordInputChanged(e: any) {
    emit('wordsChanged', e.target.value);
}

function cutoffInputChanged(e: any) {
    emit('cutoffChanged', parseFloat(e.target.value));
}
</script>


<template>
    <div class="my-1">
        <input class="bg-gray-100 outline-solid outline-1 outline-black" :defaultValue=props.defaultValue
            @input="wordInputChanged" placeholder="Words to count">
        <input class="bg-gray-100 outline-solid outline-1 outline-black" :value=props.cutoff @input="cutoffInputChanged"
            type="number" step="0.5" placeholder="Cutoff Value">
    </div>

</template>

<style scoped></style>
