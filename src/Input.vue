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
    <div>
        <input :defaultValue=props.defaultValue @input="wordInputChanged" placeholder="Words to count">
        <input :value=props.cutoff @input="cutoffInputChanged" type="number" step="0.5" placeholder="Cutoff Value">
    </div>

</template>

<style scoped></style>
