<script setup lang="ts">
import Header from "./components/Header.vue"
import Welcome from "./components/Welcome.vue"
import Statistics from "./components/Statistics.vue"
import Footer from "./components/Footer.vue";
import ToolGrid from "./components/ToolGrid.vue"
import ConversationList from "./components/ConversationList.vue"
</script>

<template>
  <Header />

  <main>
  <Welcome />
  <Statistics />
  <ToolGrid />
  <ConversationList />

  </main>
 
  <Footer />
</template>
