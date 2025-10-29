<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Don't believe every picture</h1>
    <p>Classroom materials for teaching how images get faked and checked.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>Use class-provided or synthetic images in lessons.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
