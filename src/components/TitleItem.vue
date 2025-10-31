<script>
export default {
  props: ['givenname'],
}
</script>

<template>
  <XyzTransition appear xyz="fade-100% up-100% ease-ease" class="mt-5 ml-5 mr-3" v-if="true">
    <h1 class="title">{{ givenname }}</h1>
  </XyzTransition>
</template>

<style scoped lang="scss">
.title {
  font-family: 'Cal Sans', sans-serif;
}
</style>
