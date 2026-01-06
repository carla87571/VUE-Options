<template>
  <div>
    {{ obj.counter }}
    <button @click="stopCounter">Parar contador</button>
  </div>
</template>

<script>
import { reactive, watch } from "vue";

export default {
  setup() {
    const obj = reactive({ counter: 0 });
    const intervalId = setInterval(() => obj.counter++, 50);

    watch(
      () => obj.counter,
      (valor, anterior) => {
        console.log(valor, anterior);
      }
    );

    function stopCounter() {
      clearInterval(intervalId);
    }

    return {
      obj,
      stopCounter,
    };
  },
};
</script>
