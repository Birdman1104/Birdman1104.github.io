<template>
  <section class="contact-page">
    <header class="page-intro">
      <h1>Let's get in touch</h1>
      <p class="lede">
        Reach out about an opportunity — or just to chat about gym, basketball, cooking, or anything else.
      </p>
    </header>

    <ul class="contact-list">
      <li>
        <a href="mailto:arsenmazmanyan11@gmail.com" target="_blank" rel="noopener">
          <i class="fa fa-envelope-o fa-fw" aria-hidden="true"></i>
          <span>arsenmazmanyan11@gmail.com</span>
        </a>
      </li>
      <li>
        <a href="https://www.linkedin.com/in/arsenmazmanyan1104/" target="_blank" rel="noopener">
          <i class="fa fa-linkedin fa-fw" aria-hidden="true"></i>
          <span>LinkedIn</span>
        </a>
      </li>
      <li>
        <a href="https://github.com/Birdman1104/" target="_blank" rel="noopener">
          <i class="fa fa-github fa-fw" aria-hidden="true"></i>
          <span>GitHub</span>
        </a>
      </li>
      <li>
        <a href="https://t.me/Birdman1104" target="_blank" rel="noopener">
          <i class="fa fa-telegram fa-fw" aria-hidden="true"></i>
          <span>Telegram</span>
        </a>
      </li>
    </ul>
  </section>
</template>

<style scoped lang="less">
@import "../css/variables.less";

.page-intro {
  margin-bottom: 2.5rem;
}

.lede {
  margin: 0;
  max-width: 36rem;
  color: @textMuted;
  font-size: 1.05rem;
  font-weight: 300;
}

.contact-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 0.75rem;
  max-width: 420px;
}

.contact-list a {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem 1.15rem;
  background: @surfaceColor;
  border: 1px solid @borderColor;
  border-radius: @radiusSm;
  color: @textColor;
  opacity: 1;
  font-size: 1.05rem;
  font-weight: 500;
  transition:
    border-color @durationFast @easeOut,
    background @durationFast @easeOut,
    transform @durationFast @easeOut;
}

.contact-list a:hover {
  border-color: rgba(62, 207, 142, 0.4);
  background: @surfaceElevated;
  color: @accentHover;
  transform: translateX(4px);
}

.contact-list i {
  color: @accentColor;
  font-size: 1.15rem;
  width: 1.4rem;
  text-align: center;
}
</style>
