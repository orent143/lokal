<template>
  <div ref="mapContainer" class="map-container"></div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import maplibregl from 'maplibre-gl'
import 'maplibre-gl/dist/maplibre-gl.css'

const mapContainer = ref(null)
let map = null

onMounted(() => {
  navigator.geolocation.getCurrentPosition(
    (position) => {
      const { longitude, latitude } = position.coords

      map = new maplibregl.Map({
      container: mapContainer.value,
      style: `https://api.maptiler.com/maps/streets-v4/style.json?key=${import.meta.env.VITE_MAPTILER_KEY}`,
      center: [longitude, latitude],
        zoom: 16,
        pitch: 60,
        bearing: -20,
        antialias:true
      })

      map.addControl(
        new maplibregl.GeolocateControl({
          positionOptions: { enableHighAccuracy: true },
          trackUserLocation: true
        })
      )
    },
    (error) => {
      console.error("Geolocation failed:", error)
    }
  )
})

onUnmounted(() => {
  if (map) {
    map.remove()
  }
})
</script>

<style scoped>
.map-container {
  height: 1000px;
  width: 100%;
}
</style>
