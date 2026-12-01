<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { sleep } from '@/utilities/sleep';

type User = {
  id: number;
  name: string;
  email: string;
  jp_name: string;
};

const users = ref<User[]>([]);

onMounted(async () => {
  users.value = await _fetchUsers();
});

async function _fetchUsers() {
  await sleep(1000);
  try {
    const response = await fetch('http://localhost:4000/users');
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    return (await response.json()) as User[];
  } catch (error) {
    console.error('Error fetching users:', error);
    return [];
  }
};
</script>

<template>
  <main class="main">
    <h1 class="text-3xl text-center">Users View</h1>
    <table class="table mt-8 w-full mx-auto">
      <thead>
        <tr class="table__header">
          <th class="table__th--header">ID</th>
          <th class="table__th--header">Name</th>
          <th class="table__th--header">JP Name</th>
          <th class="table__th--header">email</th>
          <th class="table__th--header"></th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="user in users" :key="user.id">
          <td>{{ user.id }}</td>
          <td>{{ user.name }}</td>
          <td>{{ user.jp_name }}</td>
          <td>{{ user.email }}</td>
          <td>
            <RouterLink :to="`/users/${user.id}`" class="btn btn--primary--outline">
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5"
                stroke="currentColor" class="size-4">
                <path stroke-linecap="round" stroke-linejoin="round"
                  d="m5.25 4.5 7.5 7.5-7.5 7.5m6-15 7.5 7.5-7.5 7.5" />
              </svg>
            </RouterLink>
          </td>
        </tr>
      </tbody>
    </table>
    <!-- Add your template content here -->
  </main>
</template>

<style scoped>
.users-view {
  padding: 20px;
}
</style>
