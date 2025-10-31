<template><div class="pulse" :style="{ backgroundColor: pulseColor }"></div></template>
<script>
export default {
  name: 'PulseItem',
  props: {
    color: {
      type: String,
      default: 'blue',
    },
  },
  computed: {
    pulseColor() {
      // Map color prop to visible colors against tile backgrounds
      const colorMap = {
        blue: '#42a5f5', // lighter blue for contrast
        yellow: '#ff6f00', // bold orange for contrast on yellow
        red: '#ef5350', // lighter red for contrast
        green: '#66bb6a', // lighter green for contrast
        white: '#d3d3d3', // light gray
      }
      // fallback to color prop if not mapped
      return colorMap[this.color] || this.color
    },
  },
}
</script>
<style scoped>
.pulse {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  animation: pulse-animation 1.4s ease-in-out infinite;
}
@keyframes pulse-animation {
  0%,
  100% {
    transform: scale(0.5);
    opacity: 0.5;
  }
  50% {
    transform: scale(1);
    opacity: 1;
  }
}
</style>
