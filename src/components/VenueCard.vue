<template>
  <div :id="id" class="card is-fullheight venue-card">
    <TransitionGroup name="venue-fade" mode="out-in">
      <div
        class="card-content is-flex is-flex-direction-column is-justify-content-center"
        :key="title + subtitle"
      >
        <span style="display: inline-flex; align-items: center">
          <PulseItem color="red" v-if="dot == 'true'" />
          <h1 class="title" style="margin-left: 10px">{{ title }}</h1>
        </span>
        <p class="subtitle" style="margin-left: 8%" v-if="dot == 'true'">{{ subtitle }}</p>
        <p class="subtitle" style="margin-left: 2%" v-if="dot == 'false'">{{ subtitle }}</p>
      </div>
    </TransitionGroup>
  </div>
</template>

<script setup>
import PulseItem from './Atoms/PulseItem.vue'
defineProps({
  id: String,
  title: String,
  subtitle: String,
  dot: Boolean,
})
</script>

<style scoped>
.venue-fade-enter-active,
.venue-fade-leave-active {
  transition: opacity 0.5s;
}
.venue-fade-enter-from,
.venue-fade-leave-to {
  opacity: 0;
}
.venue-fade-enter-to,
.venue-fade-leave-from {
  opacity: 1;
}
</style>
