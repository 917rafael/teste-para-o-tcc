<template>
  <model-viewer
    src="src/assets/casas/novs casa tcc.glb"
    alt="Modelo 3D da casa"
    auto-rotate
    camera-controls
    style="width: 100%; height: 500px;"
  ></model-viewer>
<RouterView />
</template>

<script setup>
import "@google/model-viewer";

</script>

<style scoped>
</style>
