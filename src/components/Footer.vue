<template>
  <footer class="footer">
    <div class="footer-inner">
      <div class="brand-block">
        <span class="brand-mark" aria-hidden="true"></span>
        <div class="brand-text">
          <span class="brand-name">Arsen Mazmanyan</span>
          <span class="brand-tag">HTML5 Game Developer</span>
        </div>
      </div>

      <nav class="footer-links" aria-label="Footer">
        <a href="mailto:arsenmazmanyan11@gmail.com">Email</a>
        <a href="https://www.linkedin.com/in/arsenmazmanyan1104/" target="_blank" rel="noopener">LinkedIn</a>
        <a href="https://github.com/Birdman1104/" target="_blank" rel="noopener">GitHub</a>
        <a href="https://t.me/Birdman1104" target="_blank" rel="noopener">Telegram</a>
      </nav>
    </div>
  </footer>
</template>

<style scoped lang="less">
@import "../css/variables.less";

.footer {
  width: 100%;
  border-top: 1px solid @borderColor;
  background: rgba(11, 14, 18, 0.75);
}

.footer-inner {
  max-width: @maxWidth;
  margin: 0 auto;
  padding: 1.75rem 1.25rem 2.25rem;
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
  align-items: center;
}

.brand-block {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.brand-mark {
  width: 8px;
  height: 8px;
  background: @accentColor;
  clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%);
  box-shadow: 0 0 0 3px @accentSoft;
  flex-shrink: 0;
}

.brand-text {
  display: flex;
  flex-direction: column;
  line-height: 1.2;
}

.brand-name {
  font-family: 'Syne', 'Outfit', sans-serif;
  font-weight: 700;
  font-size: 0.95rem;
  letter-spacing: -0.02em;
  color: @textColor;
}

.brand-tag {
  font-size: 0.7rem;
  color: @textDim;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.footer-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.35rem 1.25rem;
}

.footer-links a {
  color: @textMuted;
  font-size: 0.85rem;
  font-weight: 500;
  opacity: 1;
  transition: color @durationFast @easeOut;
}

.footer-links a:hover {
  color: @accentHover;
}

@media only screen and (min-width: 620px) {
  .footer-inner {
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
    padding: 1.75rem 2.5rem 2.25rem;
  }

  .footer-links {
    justify-content: flex-end;
  }
}
</style>
