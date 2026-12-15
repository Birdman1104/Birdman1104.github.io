<template>
  <section class="http-404">
    <p class="code">404</p>
    <h1>Page not found</h1>
    <p class="hint">This level doesn’t exist.</p>
    <router-link class="back" to="/">Back to home</router-link>
  </section>
</template>

<style scoped lang="less">
@import "../css/variables.less";

.http-404 {
  text-align: center;
  padding: 4rem 1rem 6rem;
}

.code {
  margin: 0;
  font-family: 'Syne', 'Outfit', sans-serif;
  font-size: clamp(5rem, 18vw, 9rem);
  font-weight: 800;
  line-height: 1;
  letter-spacing: -0.04em;
  color: @accentColor;
  opacity: 0.85;
}

h1 {
  margin: 0.5rem 0 0.75rem;
  text-align: center;
  font-size: 1.5rem;
}

.hint {
  margin: 0 0 2rem;
  color: @textMuted;
}

.back {
  display: inline-flex;
  padding: 0.7rem 1.35rem;
  background: @accentColor;
  color: #0b0e12;
  font-weight: 600;
  border-radius: @radiusSm;
  opacity: 1;
}

.back:hover {
  background: @accentHover;
  color: #0b0e12;
}
</style>
