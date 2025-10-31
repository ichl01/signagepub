<template>
  <div
    class="tile is-child is-vertical p-5 side-tile"
    :class="color"
    style="width: 100%; min-height: 51vh"
    name="venue-fade"
    :key="title + org + place + message"
    xyz="fade"
  >
    <p>
      <span style="display: inline-flex; align-items: center">
        <PulseItem :color="color" />
        <span class="title" style="margin-left: 0.5em">{{ title }}</span>
      </span>
      <span> / {{ org }}</span>
      <span> / {{ place }}</span>
    </p>
    <div class="pt-3">{{ message }}</div>
    <img :src="require('@/assets/{{ image }}')" alt="" style="width: 80%" v-if="false" />
  </div>
</template>

<script>
import PulseItem from './Atoms/PulseItem.vue'
export default {
  components: {
    PulseItem,
  },
  props: {
    title: String,
    place: String,
    org: String,
    message: String,
    color: String,
    // image: String,
  },
}
</script>

<style scoped>
/* Default (dark) theme - improved colors */
.side-tile.blue {
  background: #1565c0;
  color: #fff;
}
.side-tile.yellow {
  background: #ffd600;
  color: #222;
}
.side-tile.yellow * {
  color: #222;
}
.side-tile.red {
  background: #c62828;
  color: #fff;
}
.side-tile.green {
  background: #2e7d32;
  color: #fff;
}
.side-tile.white {
  background: #262626;
  color: #fff;
}

/* Light theme overrides */
@media (prefers-color-scheme: light) {
  .side-tile.blue {
    background: #e3f2fd;
    color: #0d47a1;
  }
  .side-tile.blue * {
    color: #0d47a1;
  }
  .side-tile.yellow {
    background: #fff9c4;
    color: #7c6500;
  }
  .side-tile.yellow * {
    color: #7c6500;
  }
  .side-tile.red {
    background: #ffcdd2;
    color: #b71c1c;
  }
  .side-tile.red * {
    color: #b71c1c;
  }
  .side-tile.green {
    background: #c8e6c9;
    color: #1b5e20;
  }
  .side-tile.green * {
    color: #1b5e20;
  }
  .side-tile.white {
    background: #f0f0f0;
    color: #444444;
  }
  .side-tile.white * {
    color: #444444;
  }
}
</style>
