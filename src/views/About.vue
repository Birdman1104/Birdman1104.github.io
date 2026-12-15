<template>
  <section class="about">
    <div class="hero">
      <div class="hero-copy">
        <p class="eyebrow">HTML5 · Playable Ads · Interactive</p>
        <h1>
          <span class="name">Arsen Mazmanyan</span>
          <span class="alias">The Birdman</span>
        </h1>
        <p class="lede">
          Game developer focused on playable ads and HTML5 games —
          building experiences that feel good to play.
        </p>
        <div class="cta-row">
          <router-link class="btn btn-primary" to="/game-projects">View games</router-link>
          <router-link class="btn btn-ghost" to="/contact">Get in touch</router-link>
        </div>
      </div>

      <div class="hero-visual">
        <div class="photo-frame">
          <img src="/img/avatar.png" alt="Arsen Mazmanyan" />
        </div>
      </div>
    </div>

    <div class="about-body">
      <p>
        I've experience making <strong>playable ads, HTML5 games, and other interactive content</strong>.
        My playables ship across
        <strong>Google, Facebook, IronSource, Unity, Vungle, Mintegral</strong> and more.
      </p>
      <p>
        I build for <strong>web, mobile, and desktop</strong> with
        <strong>Phaser 3, PixiJS, ThreeJS</strong>, and related tools —
        including physics like <strong>gravity, collisions, and movement</strong>.
      </p>
    </div>
  </section>
</template>

<style scoped lang="less">
@import "../css/variables.less";

.about {
  animation: rise-in 0.55s @easeOut both;
}

@keyframes rise-in {
  from {
    opacity: 0;
    transform: translateY(12px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.hero {
  display: grid;
  gap: 2rem;
  align-items: center;
  margin-bottom: 2.5rem;
  padding-bottom: 2rem;
  border-bottom: 1px solid @borderColor;
}

.eyebrow {
  margin: 0 0 0.75rem;
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: @accentColor;
}

h1 {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  margin: 0 0 0.9rem;
}

.name {
  font-size: clamp(2.2rem, 5vw, 3.2rem);
  font-weight: 800;
  letter-spacing: -0.04em;
  line-height: 1.05;
}

.alias {
  font-size: clamp(1rem, 2.2vw, 1.2rem);
  font-weight: 600;
  color: @textMuted;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.lede {
  margin: 0 0 1.35rem;
  max-width: 34rem;
  font-size: 1.05rem;
  line-height: 1.55;
  color: @textMuted;
  font-weight: 300;
}

.cta-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.7rem 1.35rem;
  font-family: 'Outfit', sans-serif;
  font-size: 0.9rem;
  font-weight: 600;
  letter-spacing: 0.02em;
  border-radius: @radiusSm;
  transition:
    background @durationFast @easeOut,
    color @durationFast @easeOut,
    border-color @durationFast @easeOut,
    transform @durationFast @easeOut;
}

.btn:hover {
  transform: translateY(-1px);
}

.btn-primary {
  background: @accentColor;
  color: #0b0e12;
  opacity: 1;
}

.btn-primary:hover {
  background: @accentHover;
  color: #0b0e12;
}

.btn-ghost {
  background: transparent;
  color: @textColor;
  border: 1px solid @borderColor;
  opacity: 1;
}

.btn-ghost:hover {
  border-color: rgba(62, 207, 142, 0.45);
  color: @accentHover;
}

.hero-visual {
  display: flex;
  justify-content: center;
}

.photo-frame {
  position: relative;
  width: min(240px, 65vw);
  aspect-ratio: 1;
}

.photo-frame::before {
  content: "";
  position: absolute;
  inset: -10px;
  border: 1px solid rgba(62, 207, 142, 0.25);
  border-radius: @radius;
  transform: rotate(3deg);
  transition: transform @duration @easeOut;
}

.photo-frame:hover::before {
  transform: rotate(0deg);
}

.photo-frame img {
  position: relative;
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: @radius;
  display: block;
  background: @surfaceColor;
}

.about-body {
  max-width: 42rem;
  display: grid;
  gap: 1.25rem;
  color: @textMuted;
}

.about-body strong {
  color: @textColor;
  font-weight: 600;
}

.about-body p {
  margin: 0;
}

@media only screen and (min-width: 780px) {
  .hero {
    grid-template-columns: 1.2fr 0.8fr;
    gap: 2.5rem;
  }

  .hero-visual {
    justify-content: flex-end;
  }

  .photo-frame {
    width: 260px;
  }
}
</style>
