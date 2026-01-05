<template>
  <div>
    <h2>{{ user }} Repositories</h2>
    <input v-model="searchQuery" placeholder="Buscar repositorio..." />
    <ul>
      <li v-for="repo in repositoriesMatchingSearchQuery" :key="repo.id">
        {{ repo.name }}
      </li>
    </ul>
    <div v-if="filteredRepositories">
      <p>Repos filtrados: {{ filteredRepositories.length }}</p>
    </div>
    <pre>filters: {{ filters }}</pre>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";

defineProps({
  user: {
    type: String,
    required: true,
  },
});

// State
const repositories = ref([
  { id: 1, name: "Vue" },
  { id: 2, name: "React" },
  { id: 3, name: "Angular" },
]);
const filters = ref({});
const searchQuery = ref("");

// Computed properties
const filteredRepositories = computed(() => {
  return repositories.value;
});

const repositoriesMatchingSearchQuery = computed(() => {
  if (!searchQuery.value) return repositories.value;
  return repositories.value.filter((repo) =>
    repo.name.toLowerCase().includes(searchQuery.value.toLowerCase())
  );
});
</script>
