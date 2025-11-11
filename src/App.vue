<template>
  <calendar-item date="2026-01-01" />
</template>

<script setup>
import CalendarItem from "@/components/CalendarItem.vue";

</script>

<style lang="scss">
@use "@/assets/style/vars.scss" as *;

#app {
  max-width: $app-width;
  margin: 0 auto;
  min-height: 100vh;
}
</style>
