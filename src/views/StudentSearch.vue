<template>
  <div>
    <h1>Resource Search</h1>
    <form @submit.prevent="fetchResource">
      <label>
        Enter ID:
        <input v-model.number="resourceId" type="number" min="1" required />
      </label>

      <label>
        Choose resource:
        <select v-model="resourceType" required>
          <option disabled value="">Select type</option>
          <option value="posts">Posts</option>
          <option value="todos">Todos</option>
          <option value="comments">Comments</option>
          <option value="albums">Albums</option>
          <option value="photos">Photos</option>
        </select>
      </label>

      <button type="submit">Search</button>
    </form>

    <div v-if="loading">Loading...</div>
    <div v-if="error" style="color: red;">{{ error }}</div>

    <div v-if="result">
      <h2>Result:</h2>

      <div v-if="resourceType === 'posts'">
        <p><strong>Title:</strong> {{ result.title }}</p>
        <p><strong>Body:</strong> {{ result.body }}</p>
      </div>

      <div v-else-if="resourceType === 'todos'">
        <p><strong>Title:</strong> {{ result.title }}</p>
        <p><strong>Completed:</strong> {{ result.completed ? 'Yes' : 'No' }}</p>
      </div>

      <div v-else-if="resourceType === 'comments'">
        <p><strong>Name:</strong> {{ result.name }}</p>
        <p><strong>Email:</strong> {{ result.email }}</p>
        <p><strong>Body:</strong> {{ result.body }}</p>
      </div>

      <div v-else-if="resourceType === 'albums'">
        <p><strong>Title:</strong> {{ result.title }}</p>
      </div>

      <div v-else-if="resourceType === 'photos'">
        <p><strong>Title:</strong> {{ result.title }}</p>
        <img :src="result.url" :alt="result.title" style="max-width: 300px;" />
      </div>
    </div>
  </div>
</template>

<script>
import { ref } from 'vue';

export default {
  setup() {
    const resourceId = ref(null);
    const resourceType = ref('');
    const result = ref(null);
    const loading = ref(false);
    const error = ref('');

    const fetchResource = async () => {
      error.value = '';
      result.value = null;

      if (!resourceId.value || !resourceType.value) {
        error.value = 'Please enter an ID and select a resource type.';
        return;
      }

      loading.value = true;

      try {
        const response = await fetch(`https://jsonplaceholder.typicode.com/${resourceType.value}/${resourceId.value}`);

        if (!response.ok) {
          throw new Error('Resource not found.');
        }

        const data = await response.json();
        result.value = data;
      } catch (err) {
        error.value = err.message || 'Failed to fetch resource.';
      } finally {
        loading.value = false;
      }
    };

    return {
      resourceId,
      resourceType,
      result,
      loading,
      error,
      fetchResource,
    };
  },
};
</script>
