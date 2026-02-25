<template>
  <div ref="mapContainer" class="map-container">
    <!-- existing saved tips -->
    <MapPin v-for="(tip, i) in tips" :key="i" :map="map" :lng="tip.lng" :lat="tip.lat" :label="tip.category.charAt(0)"
      :tip="tip" />

    <!-- preview pin while placing -->
    <MapPin v-if="map && pendingPin" :map="map" :lng="pendingPin.lng" :lat="pendingPin.lat" label="?" />

    <!-- Add Tip floating button -->
    <button class="add-tip-btn" :class="{ active: isPlacing }" @click="togglePlacing">
      <i :class="isPlacing ? 'pi pi-times-circle' : 'pi pi-plus-circle'" style="margin-right: 6px;"></i>
      {{ isPlacing ? 'Cancel' : 'Add Tip' }}
    </button>

    <!-- placing-mode banner -->
    <div v-if="isPlacing" class="placing-banner">
      Click on the map to drop a pin
    </div>

    <!-- modal after pin is placed -->
    <AddTipModal v-if="showModal && pendingPin" :lng="pendingPin.lng" :lat="pendingPin.lat" @close="cancelTip"
      @submit="saveTip" />
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import maplibregl from 'maplibre-gl'
import 'maplibre-gl/dist/maplibre-gl.css'
import MapPin from '@/components/MapPin.vue'
import AddTipModal from '@/components/AddTipModal.vue'

const mapContainer = ref(null)
const map = ref(null)

// tip placement flow
const isPlacing = ref(false)
const pendingPin = ref(null)
const showModal = ref(false)

// saved tips (local for now)
const tips = ref([])

let _onMapClick = null

function togglePlacing() {
  if (isPlacing.value) {
    // cancel placing mode
    isPlacing.value = false
    pendingPin.value = null
    showModal.value = false
  } else {
    isPlacing.value = true
  }
}

function cancelTip() {
  showModal.value = false
  pendingPin.value = null
  isPlacing.value = false
}

function saveTip(tip) {
  tips.value.push(tip)
  showModal.value = false
  pendingPin.value = null
  isPlacing.value = false
}

onMounted(() => {
  navigator.geolocation.getCurrentPosition(
    (position) => {
      const { longitude, latitude } = position.coords

      map.value = new maplibregl.Map({
        container: mapContainer.value,
        style: `https://api.maptiler.com/maps/streets-v4/style.json?key=${import.meta.env.VITE_MAPTILER_KEY}`,
        center: [longitude, latitude],
        zoom: 16,
        pitch: 60,
        bearing: -20,
        antialias: true
      })

      map.value.addControl(
        new maplibregl.GeolocateControl({
          positionOptions: { enableHighAccuracy: true },
          trackUserLocation: true
        })
      )

      _onMapClick = (e) => {
        if (!isPlacing.value) return
        pendingPin.value = {
          lng: e.lngLat.lng,
          lat: e.lngLat.lat
        }
        showModal.value = true
      }

      map.value.on('click', _onMapClick)
    },
    (error) => {
      console.error('Geolocation failed:', error)
    }
  )
})

onUnmounted(() => {
  if (map.value) {
    if (_onMapClick) map.value.off('click', _onMapClick)
    map.value.remove()
  }
})
</script>

<style scoped>
.map-container {
  position: relative;
  height: 100vh;
  width: 100%;
}

.add-tip-btn {
  position: absolute;
  align-items: center;
  bottom: 32px;
  right: 16px;
  z-index: 10;
  padding: 12px 22px;
  border: none;
  border-radius: 10px;
  font-size: 0.95rem;
  font-weight: 400;
  font-family: "archivo", sans-serif;
  cursor: pointer;
  background: #020617;
  color: #fff;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.3);
  transition: background 0.2s;
}

.add-tip-btn:hover {
  background: #02061760;
  color: #020617;
  font-size: 0.97rem;
  font-weight: 600;
}

.add-tip-btn.active {
  background: #cf0000;
}

.add-tip-btn.active:hover {
  background: #c03c3c5d;
}

.placing-banner {
  position: absolute;
  top: 16px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 10;
  background: rgba(0, 0, 0, 0.7);
  color: #fff;
  padding: 10px 20px;
  border-radius: 8px;
  font-size: 0.9rem;
  font-weight: 600;
  pointer-events: none;
}
</style>
