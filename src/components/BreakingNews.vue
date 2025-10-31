<script>
export default {
  props: {
    message: String,
  },
}
</script>
<template>
  <div class="mainelem">
    <p class="title marquee">{{ message }}</p>
  </div>
</template>
<style scoped>
.mainelem {
  position: absolute;
  bottom: 0;
  width: 100vw;
  background-color: #181818;
  min-height: 50px;
  font-family: 'Cal Sans', 'Noto Sans JP', sans-serif;
  font-weight: 700;
}
.marquee {
  margin: 0;
  padding-left: 100vw; /*アニメーションの範囲*/
  display: inline-block;
  white-space: nowrap;
  animation-name: marquee; /*アニメーションのクラス名*/
  animation-timing-function: linear; /*アニメーションのタイミング・進行割合の指定*/
  animation-duration: 8s; /*アニメーションの速度*/
  animation-iteration-count: infinite; /*アニメーションの動作回数*/
  margin-top: 5px;
}
@media (prefers-color-scheme: light) {
  p {
    color: white;
  }
  .mainelem {
    background-color: #2e333d;
  }
}
@media (prefers-color-scheme: dark) {
  p {
    color: #2e333d;
  }
  .mainelem {
    background-color: #ebecf0;
  }
}
@keyframes marquee {
  from {
    transform: translate(0%);
  }
  99%,
  to {
    transform: translate(-100%);
  }
}
</style>
