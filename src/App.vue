<script setup>

import HeaderComponent from "@/Pages/HeaderComponent.vue";
</script>

<template>
  <div class="main-layout">
    <header>
      <HeaderComponent/>
    </header>
    <main>13333333333</main>
    <footer>313</footer>
  </div>

</template>

<style lang="scss">
body {
  background: #080c0f;
  margin: 0;
}

.main-layout {
  header {
    height: 80px;
    background: #181818;
    border-radius:20px 20px 0 0;
  }

  main {
    flex-grow: 1;
    background: #00FFFF;
  }

  footer {
    height: 100px;
    background: #39FF14;
  }
}

</style>
