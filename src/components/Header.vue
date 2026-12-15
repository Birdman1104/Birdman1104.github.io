<template>
  <header class="header">
    <div class="header-inner">
      <router-link to="/" class="brand">
        <span class="brand-mark" aria-hidden="true"></span>
        <span class="brand-text">
          <span class="brand-name">Arsen Mazmanyan</span>
          <span class="brand-tag">Game Developer</span>
        </span>
      </router-link>

      <nav class="nav-bar" aria-label="Primary">
        <router-link to="/">About</router-link>
        <router-link to="/game-projects">Games</router-link>
        <router-link to="/resume">Resume</router-link>
        <router-link to="/contact">Contact</router-link>
      </nav>
    </div>
  </header>
</template>

<style scoped lang="less">
@import "../css/variables.less";

.header {
  width: 100%;
  position: sticky;
  top: 0;
  z-index: 20;
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
  background: rgba(11, 14, 18, 0.72);
  border-bottom: 1px solid @borderColor;
}

.header-inner {
  max-width: @maxWidth;
  margin: 0 auto;
  padding: 0.9rem 1.25rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  min-height: @navHeight;
}

.brand {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  opacity: 1;
  color: @textColor;
  flex-shrink: 0;
}

.brand:hover {
  color: @textColor;
}

.brand-mark {
  width: 10px;
  height: 10px;
  background: @accentColor;
  clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%);
  box-shadow: 0 0 0 4px @accentSoft;
  flex-shrink: 0;
}

.brand-text {
  display: flex;
  flex-direction: column;
  line-height: 1.15;
}

.brand-name {
  font-family: 'Syne', 'Outfit', sans-serif;
  font-weight: 700;
  font-size: 0.95rem;
  letter-spacing: -0.02em;
}

.brand-tag {
  font-size: 0.7rem;
  color: @textMuted;
  font-weight: 400;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

.nav-bar {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 0.15rem 0.25rem;
}

.nav-bar a {
  position: relative;
  text-transform: uppercase;
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.1em;
  padding: 0.45rem 0.65rem;
  color: @textMuted;
  opacity: 1;
  white-space: nowrap;
}

.nav-bar a::after {
  content: "";
  position: absolute;
  left: 0.65rem;
  right: 0.65rem;
  bottom: 0.2rem;
  height: 2px;
  background: @accentColor;
  transform: scaleX(0);
  transform-origin: left;
  transition: transform @duration @easeOut;
}

.nav-bar a:hover {
  color: @textColor;
}

.nav-bar a.router-link-exact-active {
  color: @textColor;
  opacity: 1;
}

.nav-bar a.router-link-exact-active::after {
  transform: scaleX(1);
}

@media only screen and (min-width: 620px) {
  .header-inner {
    padding: 0.9rem 2.5rem;
  }

  .brand-name {
    font-size: 1.05rem;
  }

  .nav-bar a {
    font-size: 0.78rem;
    padding: 0.5rem 0.85rem;
  }
}

@media only screen and (max-width: 480px) {
  .brand-text {
    display: none;
  }

  .header-inner {
    padding: 0.75rem 1rem;
  }

  .nav-bar a {
    padding: 0.4rem 0.45rem;
    letter-spacing: 0.06em;
  }
}
</style>
