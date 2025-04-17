<script setup lang="ts">
const {id} = defineProps(['id']);
</script>

<template>
  <div class="buttons-row">
    <div class="btn btn--primary--outline">
      <RouterLink :to="`/users/${parseInt(id) - 1}`">
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"
          class="size-6">
          <path stroke-linecap="round" stroke-linejoin="round" d="m18.75 4.5-7.5 7.5 7.5 7.5m-6-15L5.25 12l7.5 7.5" />
        </svg>
      </RouterLink>
    </div>
    <div class="btn btn--primary--outline">
      <RouterLink :to="`/users/${parseInt(id) + 1}`">
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"
          class="size-6">
          <path stroke-linecap="round" stroke-linejoin="round" d="m5.25 4.5 7.5 7.5-7.5 7.5m6-15 7.5 7.5-7.5 7.5" />
        </svg>
      </RouterLink>
    </div>
  </div>
</template>
