<template>
  <section class="calendar">

    <h1 class="calendar__title">{{title}}</h1>

    <div class="calendar__lang">
      <div
        v-for="lang of langs" :key="lang"
        class="calendar__lang-item"
        :class="{'calendar__lang-item--active': lang === curLang}"
        @click="setLang(lang)"
      >
        {{lang}}
      </div>
    </div>

    <div class="calendar__date">{{selectedFormatDate}}</div>

    <div class="calendar__wrap">

      <div class="calendar__month">
        <div
          class="calendar__month-btn"
          @click="setPrevMonth"
        >⮜</div>
        <div class="calendar__month-value">{{shownFormatDate}}</div>
        <div
          class="calendar__month-btn"
          @click="setNextMonth"
        >⮞</div>
      </div>

      <div class="calendar__names">
        <div
          v-for="i of 7" :key="i"
          class="calendar__names-item"
        >{{getDayName(i)}}</div>
      </div>

      <div class="calendar__days">
        <div
          v-for="i of 7 * 6" :key="i"
          class="calendar__days-item"
          :class="{'calendar__days-item--active': isActiveDay(i)}"
          @click="setCurDate( getCellNumber(i) )"
        >
          {{getCellNumber(i)}}
        </div>
      </div>

    </div>
  </section>
</template>


<script setup>
import {computed, reactive, ref} from "vue";

const props = defineProps({
  date: {
    type: String,
    default: '',
  }
})

const propsDate = Date.parse(props.date)
if (props.date && !propsDate) {
  console.error('Дата должна быть передана в формате `YYYY-MM-DD`')
}
let curDateInit = new Date( propsDate || Date.now() )

const selected = reactive({
  year: curDateInit.getFullYear(),
  month: curDateInit.getMonth(),
  day: curDateInit.getDate(),
})

const shown = reactive({
  year: selected.year,
  month: selected.month,
  day: 1,
})

const langs = ['ru', 'eng']
const curLang = ref(langs[0])
const setLang = lang => curLang.value = lang
const title = computed(() => curLang.value === 'ru' ? 'Календарь' : 'Calendar')

const optionsSelected = {
  year: 'numeric',
  month: 'long',
  day: 'numeric',
}
const optionsShown = {
  year: 'numeric',
  month: 'long',
}
const optionsDay = {
  weekday: 'short'
}

const selectedDate = computed( () => getDate(selected))
const shownDate = computed( () => getDate(shown))
const selectedFormatDate = computed(
  () => getFormatDate(selectedDate.value, optionsSelected)
)
const shownFormatDate = computed(
  () => getFormatDate(shownDate.value, optionsShown)
)

const monthFirstDay = computed( () => orderedWeekDay( shownDate.value.getDay() ) )
const monthLastDay = computed( () => getLastMonthDay(shownDate.value) )

function getDate(reactObj) {
  const date = new Date()
  date.setFullYear(reactObj.year)
  date.setMonth(reactObj.month)
  date.setDate(reactObj.day)
  return date
}
function getFormatDate(date, options) {
  if (!date instanceof Date) {
    return console.error('Вместо экземляра Date передано', date)
  }
  return date.toLocaleString(curLang.value, options)
}

function setCurDate(i) {
  if (!i) return
  selected.year = shown.year
  selected.month = shown.month
  selected.day = i
}
function setPrevMonth() {
  shown.month -= 1
}
function setNextMonth() {
  shown.month += 1
}

function getLastMonthDay(date) {
  const year = date.getFullYear()
  const month = date.getMonth() + 1
  const day = 0
  const newDate = new Date(year, month, day)
  return newDate.getDate()
}
function getCellNumber(i) {
  const curDay = i - monthFirstDay.value
  if (curDay < 1 || curDay > monthLastDay.value) return ''
  return curDay
}
function isActiveDay(i) {
  return getCellNumber(i) === selectedDate.value.getDate() &&
    selectedDate.value.getMonth() === shownDate.value.getMonth()
}
function orderedWeekDay(day) {
  if (day === 0) return 6
  return day - 1
}

function getDayName(i) {
  const today = new Date()
  const day = today.getDay()
  const diff = (day <= i) ? i - day : 7 - (day - i)
  const date = new Date(today)
  date.setDate(today.getDate() + diff)
  return getFormatDate(date, optionsDay)
}


</script>


<style lang="scss" scoped>
@use "@/assets/style/vars.scss" as *;
@use "@/assets/style/mixins.scss" as *;

.calendar {
  width: 1200px;
  max-width: 100%;
  font-size: 18px;
  margin: 1em auto;

  &__title {
    width: max-content;
    max-width: 100%;
    font-size: 2em;
    text-transform: uppercase;
    margin: 0.5em auto;
    padding-bottom: 0.1em;
    position: relative;

    &:after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 0;
      width: 100%;
      height: 2px;
      background-color: $theme-color;
    }
  }

  &__lang {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 1em;
    font-size: 1.3em;
    font-weight: bold;

    &-item {
      opacity: 0.7;
      @include text-hover;

      &--active {
        opacity: 1;
        color: $theme-color;
        @include no-hover
      }
    }
  }

  &__date {
    font-size: 1.3em;
    font-weight: bold;
    text-align: center;
    color: $theme-color;
    margin: 1em 0;
  }

  &__wrap {
    width: 15em;
    max-width: 100%;
    margin: 0 auto;
  }

  &__month {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1em;
    font-size: 1.2em;
    margin-bottom: 1em;

    &-btn {
      @include color-hover;
    }
  }

  &__names {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    margin-bottom: 0.6em;

    &-item {
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;

      &:nth-child(6),
      &:nth-child(7) {
        color: $accent;
        font-weight: bold;
      }
    }
  }

  &__days {
    display: grid;
    grid-template-columns: repeat(7, 1fr);

    &-item {
      max-width: calc(100vw / 7);
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      @include color-hover;

      &:nth-child(7n),
      &:nth-child(7n - 1) {
        color: $accent;
      }

      &--active,
      &--active:nth-child(1n) {
        color: #fff;
        background-color: $theme-color;
        @include no-hover;
      }

      &:empty {
        border: none;
      }
    }
  }
}

@media (max-width: 1200px) {
  .calendar {
    font-size: 16px;
  }
}

@media (max-width: 800px) {
  .calendar {
    font-size: 15px;
  }
}
</style>