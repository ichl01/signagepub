<script>
export default {
  props: {
    title: String,
    place: String,
    org: String,
    message: String,
    color: Number,
  },
}
</script>
<template>
  <div class="column is-one-third">
    <article class="message notifymain is-dark">
      <div class="message-header level-left">
        <p class="has-text-weight-bold">{{ title }}</p>
        <p>{{ org }}</p>
        <p>/&nbsp;&nbsp;{{ place }}</p>
      </div>
      <div class="message-body notifymain" style="overflow-wrap: break-word">
        {{ message }}
      </div>
    </article>
  </div>
</template>
<style scoped>
.notifymain {
  height: 80%;
}
</style>
