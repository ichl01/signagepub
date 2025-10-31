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
  <div class="mr-4 ml-4 mt-5">
    <article class="message is-info">
      <div class="message-header level-left">
        <p class="has-text-weight-bold">{{ title }}</p>
        <p>{{ org }}</p>
        <p>/&nbsp;&nbsp;{{ place }}</p>
      </div>
      <div class="message-body" style="overflow-wrap: break-word">
        {{ message }}
      </div>
    </article>
  </div>
</template>
<style scoped></style>
