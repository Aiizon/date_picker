<template>
    <div class="birthday-picker">
        <h2>Birthday Picker via Color Selector</h2>

        <div class="picker-container">
            <label for="color-picker">Pick your birthday as a color:</label>
            <input
                type="color"
                id="color-picker"
                v-model="colorValue"
                @input="updateDateFromColor"
            />
            <div class="color-display" :style="{ backgroundColor: colorValue }"></div>
        </div>

        <div class="date-display">
            <h3>Selected Birthday:</h3>
            <p class="birthday">{{ formattedBirthday }}</p>
            <p class="color-code">Color: {{ colorValue }}</p>
            <p class="rgb">RGB: {{ rgb.r }}, {{ rgb.g }}, {{ rgb.b }}</p>
        </div>

        <div class="manual-input">
            <h3>Or enter a date manually:</h3>
            <input
                type="date"
                v-model="dateInput"
                @change="updateColorFromDate"
                :min="minDate"
                :max="maxDate"
            />
        </div>

        <div class="explanation">
            <h4>How it works:</h4>
            <ul>
                <li><strong>Red</strong>: Year - 1900 ({{ rgb.r }} = {{ year }})</li>
                <li><strong>Green</strong>: Month ({{ rgb.g }} = {{ month }})</li>
                <li><strong>Blue</strong>: Day ({{ rgb.b }} = {{ day }})</li>
            </ul>
        </div>
    </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue';

const colorValue = ref('#7B0C1F'); // Default: RGB(123, 12, 31) = Dec 31, 2023

const rgb = ref({ r: 123, g: 12, b: 31 });
const year = ref(2023);
const month = ref(12);
const day = ref(31);
const dateInput = ref('2023-12-31');

const minDate = '1900-01-01';
const maxDate = '2155-12-31';

const formattedBirthday = computed(() => {
    const monthNames = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun',
        'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];
    return `${monthNames[month.value - 1]} ${day.value}, ${year.value}`;
});

function hexToRgb(hex) {
    const result = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex);
    return result ? {
        r: parseInt(result[1], 16),
        g: parseInt(result[2], 16),
        b: parseInt(result[3], 16)
    } : { r: 0, g: 0, b: 0 };
}

function rgbToHex(r, g, b) {
    return '#' + [r, g, b].map(x => {
        const hex = x.toString(16);
        return hex.length === 1 ? '0' + hex : hex;
    }).join('');
}

function updateDateFromColor() {
    rgb.value = hexToRgb(colorValue.value);

    // Decode RGB to date
    year.value = rgb.value.r + 1900;
    month.value = Math.max(1, Math.min(12, rgb.value.g)); // Clamp to valid month
    day.value = Math.max(1, Math.min(31, rgb.value.b)); // Clamp to valid day

    // Update the date input
    dateInput.value = `${year.value}-${String(month.value).padStart(2, '0')}-${String(day.value).padStart(2, '0')}`;
}

function updateColorFromDate() {
    const date = new Date(dateInput.value);

    year.value = date.getFullYear();
    month.value = date.getMonth() + 1;
    day.value = date.getDate();

    // Encode date to RGB
    const r = year.value - 1900;
    const g = month.value;
    const b = day.value;

    rgb.value = { r, g, b };
    colorValue.value = rgbToHex(r, g, b);
}

// Initialize from default color
updateDateFromColor();
</script>

<style scoped>
:root {
    --color-text: #333;
    --color-text-secondary: #666;
    --color-primary: #007BFF;
    --color-border: #CCC;
    --color-surface: #F9F9F9;
    --color-secondary: #EFEFEF;
}
.birthday-picker {
    max-width: 600px;
    margin: 2rem auto;
    padding: 2rem;
    font-family: system-ui, -apple-system, sans-serif;
}

h2 {
    margin-bottom: 1.5rem;
    color: var(--color-text);
}

.picker-container {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin-bottom: 2rem;
}

input[type="color"] {
    width: 80px;
    height: 80px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
}

.color-display {
    width: 80px;
    height: 80px;
    border-radius: 8px;
    border: 2px solid var(--color-border);
}

.date-display {
    padding: 1.5rem;
    background: var(--color-surface);
    border-radius: 8px;
    margin-bottom: 1.5rem;
    border: 1px solid var(--color-border);
}

.birthday {
    font-size: 2rem;
    font-weight: 600;
    margin: 0.5rem 0;
    color: var(--color-primary);
}

.color-code, .rgb {
    font-family: monospace;
    font-size: 0.9rem;
    color: var(--color-text-secondary);
}

.manual-input {
    margin: 1.5rem 0;
}

input[type="date"] {
    padding: 0.5rem;
    border-radius: 6px;
    border: 1px solid var(--color-border);
    font-size: 1rem;
}

.explanation {
    margin-top: 2rem;
    padding: 1rem;
    background: var(--color-secondary);
    border-radius: 8px;
}

.explanation h4 {
    margin-top: 0;
}

.explanation ul {
    margin: 0.5rem 0;
    padding-left: 1.5rem;
}

.explanation li {
    margin: 0.5rem 0;
    font-family: monospace;
}
</style>
