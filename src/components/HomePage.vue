<template>
  <div>{{ counter }}</div>
</template>

<script>
import { reactive, toRefs, onUnmounted } from "vue";

export default {
  setup() {
    const state = reactive({ counter: 0 });
    const interval = setInterval(() => state.counter++, 500);

    onUnmounted(() => clearInterval(interval));

    return {
      ...toRefs(state),
    };
  },
};
</script>
