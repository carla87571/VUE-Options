<template>
  <div>{{ fullName }}</div>
</template>

<script>
import { ref, computed } from "vue";

export default {
  setup() {
    const firstName = ref("Carla");
    const lastName = ref("Mendía");
    const fullName = computed(() => `${firstName.value} ${lastName.value}`);
    return {
      fullName,
    };
  },
};
</script>
