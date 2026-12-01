<script setup lang="ts">
import { onMounted } from 'vue';
import { useRouter } from 'vue-router';
import { getNonce } from '@/utilities/nonce';
type User = {
  id: number;
  name: string;
  email: string;
  jp_name: string;
};
const props = defineProps<{ user: User; focusInput?: string }>();
const emit = defineEmits(['close']);
const router = useRouter();

onMounted(() =>{
  console.log("UserEdit mounted");
  if (!props.focusInput) {
    return;
  }

  const input = document.querySelector<HTMLInputElement>(`input[name="${props.focusInput}"]`);
  if (input) {
    input.focus();
  }
})

function handleSubmit(event: SubmitEvent) {
  const formData = new FormData(event.currentTarget as HTMLFormElement);
  const user = {
    id: formData.get('id'),
    name: formData.get('name'),
    jp_name: formData.get('jp_name'),
  };

  fetch(`http://localhost:4000/users/${user.id}`, {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(user),
  })
    .then((response) => {
      if (!response.ok) {
        throw new Error('Network response was not ok');
      }
      return response.json();
    })
    .then((data) => {
      console.log('User updated:', data);
      router.push(`/users/${user.id}?nonce=${getNonce()}`); // Redirect to users page
    })
    .catch((error) => {
      console.error('Error updating user:', error);
    });
}

</script>

<template>
  <div class="buttons-row">
    <div class="text-primary">Edit mode</div>
    <button class="btn btn--primary" @click="$emit('close')">Cancel Editing</button>
  </div>

  <form @submit.prevent="handleSubmit">
    <input name="id" :value="user.id" type="hidden" />
    <div class="mt-12">
      <table class="table w-md mx-auto">
        <tbody>
          <tr>
            <th class="table__th--body w-24">ID:</th>
            <td> {{ user.id }}</td>
          </tr>
          <tr>
            <th class="table__th--body w-24">Name:</th>
            <td><input name="name" :value="user.name" class="input--inline" /></td>
          </tr>
          <tr>
            <th class="table__th--body w-24">JP Name:</th>
            <td><input name="jp_name" :value="user.jp_name" class="input--inline" /></td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="buttons-row mt-8">
      <div></div>
      <button type="submit" class="btn btn--primary">Save</button>
      <div></div>
    </div>

  </form>
</template>
