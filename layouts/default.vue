<template>
  <div class="wrap">
    <TheHeader />
    <main>
      <NuxtPage />
    </main>
    <footer class="site-foot"><NuxtLink to="/privacy/">Privacy</NuxtLink></footer>
  </div>
</template>

<script>
export default {};
</script>

<style lang="stylus">
html, body, #__nuxt
  min-height 100%
  margin 0
  padding 0
</style>
