<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
import { useMessageStore } from '@/stores/message'
import { storeToRefs } from 'pinia'
import { SpeedInsights } from '@vercel/speed-insights/vue'
const store = useMessageStore()
const { message } = storeToRefs(store)
</script>

<template>
  <SpeedInsights/>
  <div id="layout" class="text-center font-sans text-gray-700 antialias">
    <header>
      <div id="flashMessage" v-if="message" class="animate-fade">
        <h4>{{ message }}</h4>
      </div>
      <h1>Deploy with Vercel</h1>
      <div class="wrapper">
        <nav class="bg-white shadow-lg rounded-lg p-4">
          <RouterLink to="/" class="font-bold text-gray-700" exact-active-class="text-green-500">Home</RouterLink>
          <RouterLink :to="{ name: 'about' }" class="font-bold text-gray-700" exact-active-class="text-green-500">About</RouterLink>
          <RouterLink to="/students" class="font-bold text-gray-700" exact-active-class="text-green-500">Student</RouterLink>
        </nav>
      </div>
    </header>
    <RouterView />
    <SpeedInsights />
  </div>
</template>

<style>

</style>
