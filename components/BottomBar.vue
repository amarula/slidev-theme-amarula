<script>
</script>

<template>
    <div class="bottom-bar">
        <span class="left">
            {{ $slidev.configs.author || 'Amarula Solutions' }}
        </span>
        <span class="center">
            {{ $slidev.configs.event || '' }}
        </span>
        <span class="right">
            <SlideCurrentNo /> / <SlidesTotal />
        </span>
    </div>
</template>

<style scoped>
.bottom-bar {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 22px;
  padding: 0 14px;
  font-size: 10px;
  color: #000;
  background-color: #fdcb0e;
  display: flex;
  align-items: center;
  justify-content: space-between;
  z-index: 10;
}
.left {
  min-width: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.center {
  min-width: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  text-align: center;
}
.right {
  white-space: nowrap;
  text-align: right;
}
</style>
