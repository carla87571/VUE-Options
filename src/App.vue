<template>
  <HomePage firstName="Carla" lastName="Mendía" otro="algo"></HomePage>
</template>

<script>
import HomePage from "@/components/HomePage.vue";
import { provide } from "vue";
export default {
  name: "App",
  components: {
    HomePage,
  },
  setup() {
    provide("username", "CMD");
  },
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
