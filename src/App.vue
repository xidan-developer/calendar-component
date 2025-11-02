<script setup lang="ts">
import {type Ref, ref} from 'vue'
import Calendar from "@/components/Dates/Calendar.vue";

const currentLocale: Ref<string> = ref('ru-RU')
const initialDate: Ref<string> = ref('2025-02-11')
const selectedDate: Ref<string | null> = ref(null)

const handleDateSelect = (date: string): void => {
  selectedDate.value = date
}

</script>

<template>
  <div>
    <h1>Календарь</h1>

    <div class="controls">
      <label>Язык: </label>
      <select v-model="currentLocale">
        <option value="ru-RU">Русский</option>
        <option value="en-US">English</option>
        <option value="de-DE">Deutsch</option>
      </select>

      <label>Начальная дата: </label>
      <input
          type="date"
          v-model="initialDate"
      >
      <label v-if="selectedDate">Выбранная дата: {{ selectedDate }}</label>
    </div>

    <Calendar
        :initial-date="initialDate"
        :locale="currentLocale"
        @date-selected="handleDateSelect"
    />

  </div>
</template>

<style scoped>
.controls {
  margin: 20px 0;
  display: flex;
  gap: 15px;
  align-items: center;
}

.controls label {
  font-weight: bold;
}
</style>
