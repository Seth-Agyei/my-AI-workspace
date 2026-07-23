<script setup lang="ts">
import StatisticCard from './StatisticCard.vue';
</script>

<template>
    <section class="max-w-7xl mx-auto p-10 my-10
     bg-gray-200
    ">
        <h2 class="text-3xl font-bold mb-6 overline decoration-blue-500 decoration-2">
            Statistics
        </h2>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-10 
        text-center
        
        ">
            <StatisticCard 
                title="AI Tools"
                :value="12"
                color="bg-blue-600"
            />
            <StatisticCard 
                title="Favorites"
                :value="5"
                color="bg-green-600"
            />
            <StatisticCard 
                title="Prompts"
                :value="234"
                color="bg-purple-600"
            />
        </div>
    </section>
</template>