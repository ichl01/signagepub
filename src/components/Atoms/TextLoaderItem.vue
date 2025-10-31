<template><div class="text-loader" :style="{ backgroundColor: pulseColor }"></div></template>
<script>
export default {
  name: 'TextLoaderItem',
  props: {
    color: {
      type: String,
      default: 'blue',
    },
    content: {
      type: String,
      default: 'Loading',
    },
  },
}
</script>
<style scoped>
.text-loader {
  font-size: 30px;
  font-weight: 600;
  color: red;
  display: flex;
  align-items: center;
  position: relative;
}
.text-loader::after {
  content: '';
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background-color: currentColor;
  margin-left: 5px;
  animation: text-dot 1.5s infinite;
}
@keyframes text-dot {
  0%,
  20% {
    opacity: 0;
    transform: translateY(0);
  }
  40% {
    opacity: 1;
    transform: translateY(-8px);
  }
  60% {
    opacity: 1;
    transform: translateY(0);
  }
  80%,
  100% {
    opacity: 0;
  }
}
</style>
