<script lang="ts">
import LoginForm from "./components/LoginForm.vue";
import RegisterForm from "./components/RegisterForm.vue";

export default {
  name: "App",
  components: {
    LoginForm,
    RegisterForm,
  },
  data: () => ({
    showForm: "LoginForm",
  }),
};
</script>

<template>
  <div class="my-5">
    <button
      class="border border-gray-200 py-2 px-4 cursor-pointer hover:bg-gray-100 rounded-lg mr-2"
      @click="showForm = 'LoginForm'"
    >
      Login
    </button>
    <button
      class="border border-gray-200 py-2 px-4 cursor-pointer hover:bg-gray-100 rounded-lg"
      @click="showForm = 'RegisterForm'"
    >
      Register
    </button>

    <KeepAlive>
      <component :is="showForm"></component>
    </KeepAlive>
  </div>
</template>
