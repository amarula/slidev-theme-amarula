<script>
import { useDarkMode } from '@slidev/client'

const { isDark } = useDarkMode()

const logoDark = new URL('../assets/logo-small-dark.svg', import.meta.url).href
const logoWhite = new URL('../assets/logo-small-white.svg', import.meta.url).href
</script>

<template>
    <div class="top-bar">
        <img :src="isDark ? logoWhite : logoDark"
            class="logo" alt="Amarula Logo" />

        <div class="title-section">
            <div class="title-text">
                <slot name="pageTitle" />
            </div>
            <div class="accent-bar" />
        </div>
    </div>
</template>

<style scoped>
.top-bar {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 42px;
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 20px;
  padding: 0 14px;
  z-index: 10;
}
.logo {
  width: 40px;
  flex-shrink: 0;
}
.title-section {
  flex: 1;
  min-width: 0;
}
.title-text {
  font-size: 1.25rem;
  line-height: 1.15;
}
.accent-bar {
  width: 100%;
  height: 3px;
  background-color: #fdcb0e;
  border-radius: 1.5px;
  margin-top: 1px;
}
</style>
