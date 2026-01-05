<template>
  <button @click="show = !show">Menu</button>
  <transition name="fade">
    <Menu v-show="show" />
  </transition>
  <ModalNew />
</template>

<script>
import Menu from "./components/Menu.vue";
import ModalNew from "./components/ModalNew.vue";
export default {
  name: "App",
  components: {
    Menu,
    ModalNew,
  },
  data() {
    return {
      show: false,
    };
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
.fade-leave-to {
  opacity: 0;
}
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
  border: 2px solid red;
  background-color: red;
}
</style>
