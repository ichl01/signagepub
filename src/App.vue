<template>
  <div class="is-fullwidth is-fullheight">
    <div class="columns is-gapless is-fullheight app-main-columns">
      <div class="column is-two-thirds is-flex is-flex-direction-column is-fullheight p-0">
        <TitleItem :givenname="time + ' | Information'" />
        <div class="tile is-parent is-flex is-flex-direction-column is-fullheight">
          <div class="tile is-child p-0">
            <VideoFlame />
          </div>
          <!-- Venue Cards Area をコンポーネント化 -->
          <VenueCards :frcTile="frcTile" :stallTile="stallTile" class="tile is-child p-0" />
        </div>
      </div>
      <div class="column is-one-third p-0 is-fullheight">
        <!--<TitleItem givenname="イベント" />-->

        <TransitionGroup name="side-tile-fade" tag="div">
          <div v-for="(tile, idx) in sideTiles" :key="tile.title + idx">
            <SideTile
              :title="tile.title"
              :place="tile.place"
              :org="tile.org"
              :message="tile.message"
              :color="tile.color"
              :class="['side-tile-bg', tile.color]"
            />
          </div>
        </TransitionGroup>
      </div>
    </div>
    <BreakingNews message="終了しました。" />
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import TitleItem from './components/TitleItem.vue'
import VideoFlame from './components/VideoFlame.vue'
import SideTile from './components/SideTileItem.vue'
import VenueCards from './components/VenueCards.vue'
import BreakingNews from './components/BreakingNews.vue'
import '@animxyz/core'

// Data sets for side tiles (an array of arrays)
const sideTileDataSets = [
  [
    {
      title: 'HogeHoge',
      place: 'Tokyo',
      org: 'huga',
      message: 'HogeHogeをHugaHugaしてHogeしよう!',
      color: 'blue',
    },
    {
      title: 'FugaFuga',
      place: 'Osaka',
      org: 'fuga',
      message: 'fugafufaをhogehogeしてfugaしよう!',
      color: 'yellow',
    },
    {
      title: 'FugaFuga',
      place: 'Nagoya',
      org: 'fuga',
      message: 'fugafufaをhogehogeしてfugaしよう!',
      color: 'red',
    },
    {
      title: 'FugaFuga',
      place: 'Fukuoka',
      org: 'fuga',
      message: 'fugafufaをhogehogeしてfugaしよう!',
      color: 'green',
    },
    {
      title: 'FugaFuga',
      place: 'Okayama',
      org: 'fuga',
      message: 'fugafufaをhogehogeしてfugaしよう!',
      color: 'white',
    },
  ],
]
let time = ''
function showCurrentTime() {
  const now = new Date()
  const hour = now.getHours()
  const minute = String(now.getMinutes()).padStart(2, '0')
  time = `${hour}:${minute}`
}

setInterval(showCurrentTime, 10000)

// Flatten the sideTileDataSets array for easier sequential selection
const flatSideTiles = sideTileDataSets.flat()

// Initialize reactive sideTiles
const sideTiles = ref([])

let frcDataSets = [{ title: 'On Live', subtitle: '取得中...' }]
let jsonData = null // データを格納する変数
// データを取得して変数に格納する関数
const fetchData = async () => {
  try {
    const response = await fetch('https://ichl01.github.io/sirasignage/frcDataSets.json')
    if (!response.ok) {
      throw new Error('Network response was not ok')
    }
    jsonData = await response.json()
    frcDataSets = jsonData
    console.log('データが更新されました:', jsonData)
  } catch (error) {
    console.error('データの取得中にエラーが発生しました:', error)
  }
}
// 初回実行
fetchData()

// 10分ごとにデータを更新（10分 = 600000ミリ秒）
setInterval(fetchData, 300000)

// Data sets for venue cards

let stallDataSets = [{ title: 'Next', subtitle: '取得中...' }]
let jsonData2 = null
const fetchstallData = async () => {
  try {
    const response = await fetch('https://ichl01.github.io/sirasignage/stallDataSets.json')
    if (!response.ok) {
      throw new Error('Network response was not ok')
    }
    jsonData2 = await response.json()
    stallDataSets = jsonData2
    console.log('データが更新されました:', jsonData2)
  } catch (error) {
    console.error('データの取得中にエラーが発生しました:', error)
  }
}
// 初回実行
fetchstallData()
// 10分ごとにデータを更新（10分 = 600000ミリ秒）
setInterval(fetchstallData, 300000)
// Reactive venue cards initialized with the first set
const frcTile = ref({ ...frcDataSets[0] })
const stallTile = ref({ ...stallDataSets[0] })

// Index to track the current position in the array
let currentIndex = 0

function updateTiles() {
  // Select 2 tiles sequentially from the flattened array
  sideTiles.value = flatSideTiles.slice(currentIndex, currentIndex + 2)

  // Update the index to loop back to the start if necessary
  currentIndex = (currentIndex + 2) % flatSideTiles.length

  // Update venue cards (optional: keep the same logic or randomize)
  frcTile.value = { ...frcDataSets[Math.floor(Math.random() * frcDataSets.length)] }
  stallTile.value = { ...stallDataSets[Math.floor(Math.random() * stallDataSets.length)] }
}

let intervalId = null

onMounted(() => {
  updateTiles() // Initialize with the first set of tiles
  intervalId = setInterval(updateTiles, 10000) // Update every 10 seconds
})

onBeforeUnmount(() => {
  clearInterval(intervalId)
})

function doReload() {
  // reloadメソッドによりページをリロード
  window.location.reload()
}
window.addEventListener('load', function () {
  // ページ表示完了した10分後にリロード
  setTimeout(doReload, 1800000)
})
</script>

<style lang="scss">
@use '../node_modules/bulma/bulma.scss';
@import url('https://fonts.googleapis.com/css2?family=Cal+Sans&family=Noto+Sans+JP:wght@100..900&display=swap');
body {
  overflow: hidden;
}
.is-fullwidth {
  width: 100vw;
}
.is-fullheight {
  height: 100vh;
}
.venue-card {
  background-color: #222;
  color: #fff;
}
@media (prefers-color-scheme: light) {
  .venue-card {
    background-color: #fff;
    color: #222;
    box-shadow: 0 4px 24px 0 #888 !important;
  }
}
.app-main-columns {
  padding-left: 0;
  padding-right: 0;
}

/* SideTile transition animation: slide in from right, out to left */
.side-tile-fade-enter-active,
.side-tile-fade-leave-active {
  transition: all 0.5s cubic-bezier(0.55, 0, 0.1, 1);
}
.side-tile-fade-move {
  transition: transform 0.5s cubic-bezier(0.55, 0, 0.1, 1);
}
.side-tile-fade-enter-from {
  opacity: 0;
  transform: translateX(40px);
}
.side-tile-fade-enter-to {
  opacity: 1;
  transform: translateX(0);
}
.side-tile-fade-leave-from {
  opacity: 1;
  transform: translateX(0);
}
.side-tile-fade-leave-to {
  opacity: 0;
  transform: translateX(40px);
}

/* Ensure direct children of TransitionGroup are block elements for animation */
.side-tile-fade-enter-active > div,
.side-tile-fade-leave-active > div,
.side-tile-fade-move > div {
  display: block;
  position: relative;
}
</style>
