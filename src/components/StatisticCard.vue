import { defineProps } from "vue";

<script setup lang="ts">
    interface Props {
        title: string;
        value: number;
        color: string;
    }
defineProps<Props>();
</script>

<template>
    <div class="rounded-xl shadow-lg p-6 text-white
        hover:bg-gray-500 
        hover:-translate-x-10 transition 
        duration-700
    
    " :class="color">
        <h3 text-lg font-semibold>
            {{title}}
        </h3>

        <p class="text-4xl font-bold mt-4">
            {{value}}
        </p>
    </div>
</template>