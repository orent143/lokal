<template>
    <!-- marker handled directly on the map; no DOM output here -->
</template>

<script setup>
import { ref, watch, onMounted, onUnmounted } from 'vue'
import maplibregl from 'maplibre-gl'

const props = defineProps({
    map: { type: Object, default: null },
    lng: { type: Number, required: true },
    lat: { type: Number, required: true },
    label: { type: String, default: '' },
    draggable: { type: Boolean, default: false },
    tip: { type: Object, default: null }
})

const marker = ref(null)
const el = ref(null)
const popup = ref(null)
let _clickHandler = null

function createEl(label) {
    const d = document.createElement('div')
    d.className = 'custom-pin'
    d.style.cursor = 'pointer'
    d.style.display = 'flex'
    d.style.flexDirection = 'column'
    d.style.alignItems = 'center'

    // Create image element
    const img = document.createElement('img')
    img.src = '/pin.png'
    img.alt = 'Map Pin'
    img.style.width = '32px'
    img.style.height = '32px'
    img.style.display = 'block'

    d.appendChild(img)

    // Add label if provided
    if (label) {
        const labelDiv = document.createElement('div')
        labelDiv.className = 'pin-label'
        Object.assign(labelDiv.style, {
            marginTop: '4px',
            background: 'white',
            padding: '2px 6px',
            borderRadius: '4px',
            fontSize: '10px',
            boxShadow: '0 2px 4px rgba(0,0,0,0.2)',
            whiteSpace: 'nowrap'
        })
        labelDiv.textContent = label
        d.appendChild(labelDiv)
    }

    return d
}

function addMarker() {
    if (!props.map) return
    if (!el.value) el.value = createEl(props.label)
    if (marker.value) marker.value.remove()
    // create marker
    marker.value = new maplibregl.Marker({ element: el.value, draggable: props.draggable, anchor: 'bottom' })
        .setLngLat([props.lng, props.lat])

    // if this pin has tip data, attach a popup
    if (props.tip) {
        if (popup.value) {
            try { popup.value.remove() } catch (e) {}
            popup.value = null
        }
        const content = createPopupHTML(props.tip)
        popup.value = new maplibregl.Popup({ offset: 12 }).setHTML(content)
        marker.value.setPopup(popup.value)

        _clickHandler = () => {
            try {
                if (marker.value && typeof marker.value.togglePopup === 'function') {
                    marker.value.togglePopup()
                } else if (popup.value && props.map) {
                    popup.value.addTo(props.map)
                }
            } catch (e) {}
        }
        // ensure click opens the popup
        el.value.addEventListener('click', _clickHandler)
    }

    marker.value.addTo(props.map)
}

function createPopupHTML(tip) {
    function esc(s) {
        if (!s && s !== 0) return ''
        return String(s)
            .replace(/&/g, '&amp;')
            .replace(/</g, '&lt;')
            .replace(/>/g, '&gt;')
            .replace(/"/g, '&quot;')
            .replace(/'/g, '&#39;')
    }
    return `
        <div class="tip-popup">
            <strong>${esc(tip.category || '')}</strong>
            <div style="margin-top:6px">${esc(tip.text || '')}</div>
            <div style="margin-top:8px;font-size:0.85em;color:#666">by ${esc(tip.nickname || 'Anonymous')}</div>
        </div>
    `
}

watch(
    () => [props.lng, props.lat],
    ([lng, lat]) => {
        if (!marker.value && props.map) {
            addMarker()
            return
        }
        if (marker.value) marker.value.setLngLat([lng, lat])
    }
)


watch(() => props.label, (label) => {
    if (!el.value) return
    // Update label if it exists
    let labelDiv = el.value.querySelector('.pin-label')
    if (label) {
        if (!labelDiv) {
            labelDiv = document.createElement('div')
            labelDiv.className = 'pin-label'
            el.value.appendChild(labelDiv)
        }
        labelDiv.textContent = label
    } else if (labelDiv) {
        labelDiv.remove()
    }
})

watch(() => props.map, (newMap, oldMap) => {
    if (oldMap && marker.value) {
        // clean up marker and popup from old map
        if (_clickHandler && el.value) el.value.removeEventListener('click', _clickHandler)
        try { if (popup.value) popup.value.remove() } catch (e) {}
        try { marker.value.remove() } catch (e) {}
        marker.value = null
        popup.value = null
        el.value = null
    }
    if (newMap) addMarker()
})

watch(() => props.tip, (newTip, oldTip) => {
    // re-create popup when tip changes
    if (!marker.value) return
    if (_clickHandler && el.value) el.value.removeEventListener('click', _clickHandler)
    if (popup.value) {
        try { popup.value.remove() } catch (e) {}
        popup.value = null
    }
    if (newTip) {
        const content = createPopupHTML(newTip)
        popup.value = new maplibregl.Popup({ offset: 12 }).setHTML(content)
        marker.value.setPopup(popup.value)
        _clickHandler = () => {
            try {
                if (marker.value && typeof marker.value.togglePopup === 'function') {
                    marker.value.togglePopup()
                } else if (popup.value && props.map) {
                    popup.value.addTo(props.map)
                }
            } catch (e) {}
        }
        if (el.value) el.value.addEventListener('click', _clickHandler)
    } else {
        // no tip -> ensure no popup
        try { marker.value.setPopup(null) } catch (e) {}
    }
})

onMounted(() => {
    if (props.map) addMarker()
})

onUnmounted(() => {
    if (marker.value) {
        if (_clickHandler && el.value) el.value.removeEventListener('click', _clickHandler)
        try { if (popup.value) popup.value.remove() } catch (e) {}
        try { marker.value.remove() } catch (e) {}
        marker.value = null
        popup.value = null
    }
    el.value = null
})
</script>

<style scoped>
.custom-pin {
    cursor: pointer;
    display: flex;
    flex-direction: column;
    align-items: center;
}

.pin-label {
    margin-top: 4px;
    background: white;
    padding: 2px 6px;
    border-radius: 4px;
    font-size: 10px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.2);
    white-space: nowrap;
}
</style>
