<script setup lang="ts">
import { ref } from "vue";
import { invoke } from "@tauri-apps/api/core";
import "./assets/main.css";

const greetMsg = ref("");
const name = ref("");

async function oauth() {
  // greetMsg.value = await invoke("greet", { name: name.value });
}
</script>

<template>
  <main class="">
    <h1 class="">Neeki Twitch Chat TTS</h1>

    <form class="" @submit.prevent="oauth">
      <input id="oauth-input" v-model="name" placeholder="Oauth Token" />
      <button type="submit">Greet</button>
    </form>
    <p>{{ greetMsg }}</p>
  </main>
</template>

<style scoped>

</style>