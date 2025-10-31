<template>
  <div class="columns is-variable is-3 venue-cards-row">
    <div class="column">
      <VenueCard
        id="Nearby-Event-Venues-FRC"
        dot="true"
        :title="frcTile.title"
        :subtitle="frcTile.subtitle"
      />
    </div>
    <div class="column">
      <VenueCard
        id="Nearby-Event-Venues-Stall"
        :title="stallTile.title"
        :subtitle="stallTile.subtitle"
        dot="false"
      />
    </div>
  </div>
</template>

<script setup>
import VenueCard from './VenueCard.vue'
defineProps({
  frcTile: { type: Object, required: true },
  stallTile: { type: Object, required: true },
})
</script>
<style scoped>
.venue-cards-row {
  margin-top: 0.75rem;
  margin-bottom: 0;
}
.columns {
  margin-left: 0;
  margin-right: 0;
}
.column {
  padding-left: 1rem;
  padding-right: 1rem;
}
</style>
