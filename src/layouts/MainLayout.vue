<script setup lang="ts">
import { ref, onErrorCaptured } from 'vue';
import Error from '@/components/Error.vue';
const hasError = ref(false);

onErrorCaptured((err, instance, info) => {
  hasError.value = true;

  console.error('Error captured:', err);
  console.error('Component instance:', instance);
  console.error('Error info:', info);
  return false;
});
</script>

<template>
  <Suspense>
    <template #default>
      <div v-if="hasError">
        <Error />
      </div>
      <div v-else>
        <nav class="top-nav">
          <div class="top-nav__logo">Vue CRUD</div>
          <RouterLink to="/" class="top-nav__link">Home</RouterLink>
          <RouterLink to="/users" class="top-nav__link">Users Suspense</RouterLink>
          <RouterLink to="/users-no-suspense" class="top-nav__link">Users no Suspense</RouterLink>
          <div></div>
        </nav>

        <RouterView :key="$route.fullPath" />
      </div>
    </template>
    <template #fallback>
      <div class="loading">
        <p>Loading...</p>
      </div>
    </template>

  </Suspense>
</template>
