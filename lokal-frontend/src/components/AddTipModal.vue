<template>
    <div class="modal-overlay" @click.self="$emit('close')">
        <div class="modal-card">
            <h2>Add a Tip</h2>
            <p class="modal-coords">
                📍 {{ lat.toFixed(5) }}, {{ lng.toFixed(5) }}
            </p>

            <label for="tip-text">Tip</label>
            <textarea id="tip-text" v-model="form.text" placeholder="Share your local secret tip…" rows="3" />

            <label for="tip-category">Category</label>
            <select id="tip-category" v-model="form.category">
                <option value="" disabled>Select a category</option>
                <option v-for="cat in categories" :key="cat" :value="cat">
                    {{ cat }}
                </option>
            </select>

            <label for="tip-nickname">Nickname (optional)</label>
            <input id="tip-nickname" v-model="form.nickname" placeholder="Anonymous" />

            <div class="modal-actions">
                <button class="btn cancel" @click="$emit('close')">Cancel</button>
                <button class="btn submit" :disabled="!form.text || !form.category" @click="submit">
                    Submit Tip
                </button>
            </div>
        </div>
    </div>
</template>

<script setup>
import { reactive } from 'vue'

const props = defineProps({
    lng: { type: Number, required: true },
    lat: { type: Number, required: true }
})

const emit = defineEmits(['close', 'submit'])

const categories = ['Food', 'Transport', 'Events', 'Misc']

const form = reactive({
    text: '',
    category: '',
    nickname: ''
})

function submit() {
    emit('submit', {
        lng: props.lng,
        lat: props.lat,
        text: form.text,
        category: form.category,
        nickname: form.nickname || 'Anonymous'
    })
}
</script>

<style scoped>
.modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.5);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1000;
}

.modal-card {
    background: #fff;
    border-radius: 12px;
    padding: 28px 24px;
    width: 380px;
    max-width: 92vw;
    box-shadow: 0 8px 30px rgba(0, 0, 0, 0.25);
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.modal-card h2 {
    margin: 0 0 4px;
    font-size: 1.25rem;
}

.modal-coords {
    margin: 0;
    font-size: 0.8rem;
    color: #666;
}

label {
    font-weight: 600;
    font-size: 0.85rem;
    margin-top: 4px;
}

textarea,
input,
select {
    width: 100%;
    padding: 10px 12px;
    border: 1px solid #ccc;
    border-radius: 8px;
    font-size: 0.9rem;
    font-family: inherit;
    box-sizing: border-box;
}

textarea:focus,
input:focus,
select:focus {
    outline: none;
    border-color: #4a90d9;
    box-shadow: 0 0 0 2px rgba(74, 144, 217, 0.25);
}

.modal-actions {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    margin-top: 8px;
}

.btn {
    padding: 10px 20px;
    border: none;
    border-radius: 8px;
    font-size: 0.9rem;
    cursor: pointer;
    font-weight: 600;
}

.btn.cancel {
    background: #e8e8e8;
    color: #333;
}

.btn.cancel:hover {
    background: #d4d4d4;
}

.btn.submit {
    background: #4a90d9;
    color: #fff;
}

.btn.submit:hover {
    background: #3a7bc8;
}

.btn.submit:disabled {
    opacity: 0.5;
    cursor: not-allowed;
}
</style>
