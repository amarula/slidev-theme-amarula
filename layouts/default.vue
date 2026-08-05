<script setup>
</script>

<template>
  <div class="slidev-layout slide-root">
    <TopBar v-if="$slots.title">
      <template #pageTitle>
        <slot name="title" />
      </template>
    </TopBar>
    <div class="slide-body">
      <slot name="body" />
    </div>
    <BottomBar />
  </div>
</template>

<style scoped>
.slide-root {
  position: relative;
  width: 100%;
  height: 100%;
  overflow: hidden;
}
.slide-body {
  position: absolute;
  top: 42px;
  bottom: 22px;
  left: 0;
  right: 0;
  padding: 12px 36px;
  overflow-y: auto;
  overflow-x: hidden;
}
</style>
