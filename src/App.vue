<script setup lang="ts">
import { Suspense } from 'vue'
import { RouterLink, RouterView } from 'vue-router'
import HelloWorld from './components/HelloWorld.vue'
import TestComp from './components/TestComp.vue'
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <RouterView :key="$route.fullPath" />
</template>

<style scoped>
</style>
