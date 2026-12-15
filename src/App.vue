<template>
  <div class="app-shell">
    <div class="atmosphere" aria-hidden="true"></div>
    <Header />
    <div class="main">
      <router-view v-slot="{ Component }">
        <transition name="page" mode="out-in">
          <component :is="Component" />
        </transition>
      </router-view>
    </div>
    <Footer />
  </div>
</template>

<script setup lang="ts">
import Header from './components/Header.vue';
import Footer from './components/Footer.vue';
import Helpers from './helpers';

Helpers.preloadImages([
  "img/projects/project-1-icon.png",
  "img/projects/project-2-icon.png",
  "img/projects/project-3-icon.png"
]);
</script>

<style lang="less">
@import './css/projects.less';
@import './css/variables.less';

*,
*::before,
*::after {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

html, body {
  margin: 0;
  min-height: 100%;
  background-color: @bodyBgColor;
}

#app {
  min-height: 100vh;
  color: @textColor;
  font-family: 'Outfit', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-size: 1.05rem;
  line-height: 1.65;
  font-weight: 400;
  text-align: left;
}

.app-shell {
  position: relative;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background:
    radial-gradient(ellipse 80% 50% at 10% -10%, rgba(62, 207, 142, 0.09), transparent 50%),
    radial-gradient(ellipse 60% 40% at 90% 0%, rgba(56, 120, 180, 0.08), transparent 45%),
    linear-gradient(180deg, @contentBgColor 0%, @bodyBgColor 100%);
}

.atmosphere {
  pointer-events: none;
  position: fixed;
  inset: 0;
  z-index: 0;
  opacity: 0.35;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
  background-size: 64px 64px;
  mask-image: radial-gradient(ellipse 70% 60% at 50% 20%, black, transparent);
}

.header,
.main,
.footer {
  position: relative;
  z-index: 1;
}

h1, h2, h3, h4, h5 {
  font-family: 'Syne', 'Outfit', sans-serif;
  text-align: left;
  letter-spacing: -0.02em;
  line-height: 1.15;
  font-weight: 700;
  color: @textColor;
}

a {
  color: @textColor;
  text-decoration: none;
  transition: color @durationFast @easeOut, opacity @durationFast @easeOut;
}

a:hover {
  color: @accentHover;
}

h1 {
  font-size: clamp(2.2rem, 5vw, 3.4rem);
  font-weight: 800;
  margin: 0 0 1.5rem;
  letter-spacing: -0.03em;
}

h2 {
  font-size: clamp(1.5rem, 3vw, 1.9rem);
  margin: 0 0 1rem;
}

.main {
  flex: 1;
  width: 100%;
  max-width: @maxWidth;
  margin: 0 auto;
  padding: 1.25rem 1.25rem 4rem;
}

.main h1 {
  scroll-margin-top: calc(@navHeight + 1rem);
}

@media only screen and (min-width: 620px) {
  .main {
    padding: 1.75rem 2.5rem 5rem;
  }
}

.page-enter-active,
.page-leave-active {
  transition:
    opacity @duration @easeOut,
    transform @duration @easeOut;
}

.page-enter-from {
  opacity: 0;
  transform: translateY(10px);
}

.page-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}
</style>
