<script setup lang="ts">
import {ref, computed, watch, onMounted, type ComputedRef, type Ref} from 'vue'

interface LocaleData {
  months: string[];
  weekdays: string[];
}

interface DateItem {
  date: Date;
  day: number;
  isCurrentMonth: boolean;
  isSelected: boolean;
  isToday: boolean;
}

type Locales = Record<string, LocaleData>;

const props = defineProps({
  initialDate: {
    type: String,
    default: null
  },
  locale: {
    type: String,
    default: 'ru-RU'
  }
})

const emit = defineEmits(['dateSelected'])

const currentDate: Ref<Date> = ref(new Date())
const selectedDate: Ref<Date | null> = ref(null)

const locales: Locales = {
  'ru-RU': {
    months: ['Январь', 'Февраль', 'Март', 'Апрель', 'Май', 'Июнь', 'Июль', 'Август', 'Сентябрь', 'Октябрь', 'Ноябрь', 'Декабрь'],
    weekdays: ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс']
  },
  'en-US': {
    months: ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'],
    weekdays: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
  },
  'de-DE': {
    months: ['Januar', 'Februar', 'März', 'April', 'Mai', 'Juni', 'Juli', 'August', 'September', 'Oktober', 'November', 'Dezember'],
    weekdays: ['Mo', 'Di', 'Mi', 'Do', 'Fr', 'Sa', 'So']
  }
} as const

const currentLocale: ComputedRef<LocaleData | undefined> = computed(() => {
  return locales[props.locale] || locales['ru-RU']
})

const localeDays: ComputedRef<string[] | undefined> = computed(() => {
  return currentLocale.value?.weekdays
})

const currentMonthYear: ComputedRef<string> = computed(() => {
  const month = currentLocale.value?.months[currentDate.value.getMonth()]
  const year = currentDate.value.getFullYear()
  return `${month} ${year}`
})

const calendarDays: ComputedRef<DateItem[]> = computed(() => {
  const year = currentDate.value.getFullYear()
  const month = currentDate.value.getMonth()

  const firstDay = new Date(year, month, 1)
  const lastDay = new Date(year, month + 1, 0)
  const firstDayOfWeek = firstDay.getDay() === 0 ? 6 : firstDay.getDay() - 1

  const days = []
  const prevMonthLastDay = new Date(year, month, 0).getDate()
  for (let i = firstDayOfWeek - 1; i >= 0; i--) {
    const day = prevMonthLastDay - i
    days.push({
      day,
      date: new Date(year, month - 1, day),
      isCurrentMonth: false,
      isToday: isToday(new Date(year, month - 1, day)),
      isSelected: isSelected(new Date(year, month - 1, day))
    })
  }

  for (let i = 1; i <= lastDay.getDate(); i++) {
    const date = new Date(year, month, i)
    days.push({
      day: i,
      date,
      isCurrentMonth: true,
      isToday: isToday(date),
      isSelected: isSelected(date)
    })
  }

  const daysNeeded = 42 - days.length // 6 строк по 7 дней
  for (let i = 1; i <= daysNeeded; i++) {
    const date = new Date(year, month + 1, i)
    days.push({
      day: i,
      date,
      isCurrentMonth: false,
      isToday: isToday(date),
      isSelected: isSelected(date)
    })
  }

  return days
})

const isToday = (date: Date): boolean => {
  const today = new Date()
  return date.toDateString() === today.toDateString()
}

const isSelected = (date: Date): boolean => {
  if (!selectedDate.value) return false
  return date.toDateString() === selectedDate.value.toDateString()
}

const prevMonth = (): void => {
  currentDate.value = new Date(
      currentDate.value.getFullYear(),
      currentDate.value.getMonth() - 1,
      1
  )
}

const nextMonth = (): void => {
  currentDate.value = new Date(
      currentDate.value.getFullYear(),
      currentDate.value.getMonth() + 1,
      1
  )
}

const selectDate = (day: DateItem) => {
  if (day.isCurrentMonth) {
    selectedDate.value = day.date
    emit('dateSelected', formatDate(day.date))
  }
}

const formatDate = (date: Date): string => {
  const year = date.getFullYear()
  const month = String(date.getMonth() + 1).padStart(2, '0')
  const day = String(date.getDate()).padStart(2, '0')
  return `${year}-${month}-${day}`
}

const parseDate = (dateString: string): Date => {
  if (!dateString) return new Date()
  const parts = dateString.split('-')

  if (parts.length !== 3) return new Date()

  const year = parseInt(parts[0] as string)
  const month = parseInt(parts[1] as string)
  const day = parseInt(parts[2] as string)

  if (isNaN(year) || isNaN(month) || isNaN(day)) {
    return new Date()
  }

  return new Date(year, month - 1, day)
}

watch(() => props.initialDate, (newDate) => {
  if (newDate) {
    const parsedDate = parseDate(newDate)
    currentDate.value = new Date(parsedDate.getFullYear(), parsedDate.getMonth(), 1)
    selectedDate.value = parsedDate
  }
})

watch(() => props.locale, () => {
  currentDate.value = new Date(currentDate.value)
})

onMounted(() => {
  if (props.initialDate) {
    const parsedDate = parseDate(props.initialDate)
    currentDate.value = new Date(parsedDate.getFullYear(), parsedDate.getMonth(), 1)
    selectedDate.value = parsedDate
  } else {
    selectedDate.value = new Date()
  }
})
</script>

<template>
  <div class="calendar">
    <div class="calendar-header">
      <span @click="prevMonth" class="nav-button">&#9668;</span>
      <h2>{{ currentMonthYear }}</h2>
      <span @click="nextMonth" class="nav-button">&#9658;</span>
    </div>

    <div class="weekdays">
      <div
          v-for="day in localeDays"
          :key="day"
          class="weekday"
      >
        {{ day }}
      </div>
    </div>

    <div class="days-grid">
      <div
          v-for="(day, index) in calendarDays"
          :key="index"
          :class="[
          'day',
          {
            'other-month': !day.isCurrentMonth,
            'today': day.isToday,
            'selected': day.isSelected
          }
        ]"
          @click="selectDate(day)"
      >
        {{ day.day }}
      </div>
    </div>
  </div>
</template>

<style scoped>
.calendar {
  max-width: 250px;
  font-family: Arial, sans-serif;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 8px;
  background: white;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  padding: 0 8px;
}

.calendar-header h2 {
  margin: 0;
  font-size: 1.2em;
  color: #333;
}

.nav-button {
  background: #f5f5f5;
  cursor: pointer;
  font-size: 16px;
}

.weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
  margin-bottom: 8px;
}

.weekday {
  text-align: center;
  font-weight: bold;
  font-size: 0.9em;
  color: #666;
  padding: 8px 0;
}

.days-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
}

.day {
  text-align: center;
  padding: 5px 0;
  border-radius: 2px;
  cursor: pointer;
  transition: all 0.2s;
  border: 1px solid transparent;
}

.day:hover {
  background: #f0f0f0;
  border-color: #ddd;
}

.day.other-month {
  color: #ccc;
  cursor: not-allowed;
}

.day.today {
  background: #e3f2fd;
  border-color: #2196f3;
  color: #1976d2;
  font-weight: bold;
}

.day.selected {
  border: 1px solid #2196f3;
}

</style>