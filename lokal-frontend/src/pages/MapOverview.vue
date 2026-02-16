<template>
      <div ref="mapContainer" class="map-container"></div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import maplibregl from 'maplibre-gl';
import 'maplibre-gl/dist/maplibre-gl.css';

const mapContainer = ref(null);
let map = null;

onMounted(() => {
  map = new maplibregl.Map({
    container: mapContainer.value,
    style: 'https://api.maptiler.com', // Replace with your map style URL and API key
    center: [16.6266, 49.2126], // Starting position [lng, lat]
    zoom: 10,
  });

  // Optional: Add navigation controls
  map.addControl(new maplibregl.NavigationControl(), 'top-right');
});

onUnmounted(() => {
  if (map) {
    map.remove();
  }
});
</script>

<style scoped>
.map-container {
  height: 500px;
  width: 100%;
}
</style>