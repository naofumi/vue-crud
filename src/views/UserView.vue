<script setup lang="ts">
import { ref, onMounted, onBeforeMount } from 'vue';
import { useRoute, RouterLink } from 'vue-router';
import { sleep } from '@/utilities/sleep';
import UserEdit from '@/components/UserEdit.vue';
import Spinner from '@/components/Spinner.vue';

type User = {
  id: number;
  name: string;
  email: string;
  jp_name: string;
};

const route = useRoute();
const user = await _fetchUser();
const isEditMode = ref(false);
const focusInput = ref("ffoo");

function enterEditMode(name: string) {
  focusInput.value = name
  isEditMode.value = true;
}

async function _fetchUser(): Promise<User> {
  const userId = Array.isArray(route.params.id) ? route.params.id[0] : route.params.id;

  try {
    const response = await fetch("http://localhost:4000/users/" + userId);
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    return (await response.json()) as User;
  } catch (error) {
    console.error('Error fetching user:', error);
    throw error;
  }
};
</script>

<template>
  <main class="main">
    <h1 class="text-3xl text-center">User Detail</h1>

    <div v-if="isEditMode">
      <UserEdit :user="user" @close="isEditMode = false" :focusInput="focusInput" />
    </div>

    <div v-else>
      <div class="buttons-row">
        <div></div>
        <button class="btn btn--primary" @click="isEditMode = true">Edit User</button>
      </div>
      <Spinner :id="`${user.id}`" />

      <div class="mt-12">
        <table class="table w-md mx-auto">
          <tbody>
            <tr>
              <th class="table__th--body w-24">ID:</th>
              <td> {{ user.id }}</td>
            </tr>
            <tr>
              <th class="table__th--body w-24">Name:</th>
              <td @click="enterEditMode('name')">{{ user.name }}</td>
            </tr>
            <tr>
              <th class="table__th--body w-24">Email:</th>
              <td @click="enterEditMode('email')">{{ user.email }}</td>
            </tr>
            <tr>
              <th class="table__th--body w-24">JP Name:</th>
              <td @click="enterEditMode('jp_name')">{{ user.jp_name }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <RouterLink to="/users/1">User 1</RouterLink>
    <RouterLink to="/users/2">User 2</RouterLink>
  </main>
</template>


<style scoped>
.users-view {
  padding: 20px;
}
</style>
