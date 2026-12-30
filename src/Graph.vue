<script setup lang="ts">
import { ref, watchEffect } from 'vue'
import KT3Utils from './KT3Utils.ts';
import { Bar, Doughnut } from 'vue-chartjs';
import { Chart, CategoryScale, ArcElement, Tooltip, Legend } from 'chart.js/auto'
import AnnotationPlugin from 'chartjs-plugin-annotation';

Chart.register(CategoryScale, ArcElement, Tooltip, Legend);
Chart.register(AnnotationPlugin);

let props = defineProps(
    {
        words: { type: Array<string>, required: true },
        cutoff: { type: Number, required: true },
    }
);

let titles = ref(props.words);
let percentageOver = ref(0);
let percentageUnder = ref(0);

const doughnutData = ref({
    labels: ['Over', 'Under'],
    datasets: [
        {
            backgroundColor: ['#000088', '#880000'],
            data: [0, 0]
        }
    ]
});

const doughnutOptions = {
    responsive: true,
    maintainAspectRatio: true
}

watchEffect(() => {
    let wordCount: Array<number> = KT3Utils.wordTimeLine(props.words);

    let over: number = 0;
    let under: number = 0;

    wordCount.forEach((count) => {
        if (count > props.cutoff) {
            over++;
        }
        if (count < props.cutoff) {
            under++;
        }
    });

    doughnutData.value = {
        labels: ['Over', 'Under'],
        datasets: [
            {
                backgroundColor: ['#000088', '#880000'],
                data: [over, under]
            }
        ]
    };

    let total = over + under;
    percentageOver.value = over / total * 100;
    percentageUnder.value = under / total * 100;
})

const chartData = ref({
    labels: KT3Utils.timeline(),
    datasets: [{ data: KT3Utils.wordTimeLine(props.words), backgroundColor: KT3Utils.royalColors() }]
});

watchEffect(() => {
    chartData.value = {
        labels: KT3Utils.timeline(),
        datasets: [{ data: KT3Utils.wordTimeLine(props.words), backgroundColor: KT3Utils.royalColors() }]
    }

    titles.value = [];
    props.words.forEach((word) => {
        titles.value.push(word.toUpperCase());
    });
});

const chartOptions = ref({
    responsive: true,
    maintainAspectRatio: true,
    plugins: {
        legend: { display: false, },
        annotation: {
            annotations: {
                line: {
                    scaleID: 'y',
                    value: props.cutoff,
                    borderWidth: 2,
                    borderColor: 'red'
                },
            },
        },
    },
});

watchEffect(() => {
    chartOptions.value = {
        responsive: true,
        maintainAspectRatio: true,
        plugins: {
            legend: { display: false, },
            annotation: {
                annotations: {
                    line: {
                        scaleID: 'y',
                        value: props.cutoff,
                        borderWidth: 2,
                        borderColor: 'red'
                    },
                },
            },
        },
    }
});

</script>

<template>
    <div class=" bg-gray-100 outline-solid outline-black outline-1 flex my-4">
        <div class="w-4/6">
            <Bar :data=chartData :options=chartOptions></Bar>
            <div class="w-1/2">
                <Doughnut :data="doughnutData" :options="doughnutOptions" />
            </div>
        </div>

        <div class="w-2/6">
            <h2>{{ titles }}</h2>
            <ul>
                <li>Over {{ props.cutoff }}: {{ percentageOver.toFixed(2) }}%</li>
                <li>Under {{ props.cutoff }}: {{ percentageUnder.toFixed(2) }}%</li>
            </ul>
        </div>
    </div>
</template>

<style scoped></style>
