<template>
  <section class="resume-page">
    <div class="resume-hero">
      <div class="intro">
        <h1>Resume</h1>
        <p class="lede">
          <strong>Arsen Mazmanyan</strong>
          <span class="alias">(The Birdman)</span> —
          HTML5 game developer with 4+ years of experience.
          Physics-friendly builds: gravity, collisions, movement.
        </p>
        <p class="cta-text">
          Have an interesting offer?
          <router-link to="/contact">Get in touch</router-link>.
        </p>
        <a class="download-link" href="d/CV_Arsen_Mazmanyan.pdf" target="_blank" rel="noopener">
          <i class="fa fa-download fa-fw" aria-hidden="true"></i>
          Download CV
        </a>
      </div>

      <div class="photo">
        <img src="/img/resume-photo.png" alt="Arsen Mazmanyan" />
      </div>
    </div>

    <div class="full-content">
      <h2>Work experience</h2>
      <WorkExperience v-for="work in workExperienceData" :key="work.startDate" :work="work" />

      <h2>Skills</h2>
      <div class="skills-grid">
        <div class="skill-set">
          <h3>Hard skills</h3>
          <SkillRate name="JavaScript" :rate="5" />
          <SkillRate name="PixiJS" :rate="5" />
          <SkillRate name="HTML5 Game Development" :rate="5" />
          <SkillRate name="Phaser3" :rate="4" />
          <SkillRate name="TypeScript" :rate="4" />
          <SkillRate name="Adobe Photoshop" :rate="3" />
          <SkillRate name="Vue.js" :rate="3" />
          <SkillRate name="React" :rate="3" />
          <SkillRate name="ThreeJS" :rate="3" />
          <SkillRate name="MatterJS" :rate="3" />
        </div>

        <div class="skill-set">
          <h3>Soft skills</h3>
          <SkillRate name="Adaptability" :rate="5" />
          <SkillRate name="Teamwork" :rate="5" />
          <SkillRate name="Problem Solving" :rate="5" />
          <SkillRate name="Open for Healthy Criticism" :rate="4" />
          <SkillRate name="Confidence" :rate="4" />
          <SkillRate name="Communication" :rate="4" />
          <SkillRate name="Collaboration" :rate="4" />
        </div>
      </div>

      <h2>Education</h2>
      <div class="edu-list">
        <article class="edu-item">
          <h3>Yerevan State University</h3>
          <p class="edu-meta">Faculty of Informatics and Applied Math · 2019 – 2023</p>
          <p class="edu-detail">Thesis: Making 2D Web Games Engine</p>
        </article>
        <article class="edu-item">
          <h3>Yerevan State University</h3>
          <p class="edu-meta">Faculty of Information Security · 2018 – 2019</p>
        </article>
      </div>

      <h2>Languages</h2>
      <div class="lang-list">
        <div class="lang-item">
          <span class="lang-name">Armenian</span>
          <span class="lang-level">Native</span>
        </div>
        <div class="lang-item">
          <span class="lang-name">Russian</span>
          <span class="lang-level">Intermediate</span>
        </div>
        <div class="lang-item">
          <span class="lang-name">English</span>
          <span class="lang-level">Intermediate</span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import SkillRate from "@/components/SkillRate.vue";
import WorkExperience from "@/components/WorkExperience.vue";
import workExperienceData from "@/data/WorkExperienceData";
</script>

<style scoped lang="less">
@import "../css/variables.less";

.resume-hero {
  display: grid;
  gap: 2rem;
  margin-bottom: 2.5rem;
  padding-bottom: 2.5rem;
  border-bottom: 1px solid @borderColor;
  align-items: start;
}

.lede {
  margin: 0 0 1rem;
  max-width: 36rem;
  color: @textMuted;
  font-size: 1.05rem;
  font-weight: 300;
  line-height: 1.65;
}

.lede strong {
  color: @textColor;
  font-weight: 600;
}

.alias {
  color: @textDim;
  font-style: italic;
}

.cta-text {
  margin: 0 0 1.5rem;
  color: @textMuted;
}

.cta-text a {
  color: @accentColor;
  opacity: 1;
  text-decoration: underline;
  text-underline-offset: 3px;
}

.cta-text a:hover {
  color: @accentHover;
}

.download-link {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.7rem 1.25rem;
  background: @accentColor;
  color: #0b0e12;
  font-weight: 600;
  font-size: 0.9rem;
  border-radius: @radiusSm;
  opacity: 1;
  transition:
    background @durationFast @easeOut,
    transform @durationFast @easeOut;
}

.download-link:hover {
  background: @accentHover;
  color: #0b0e12;
  transform: translateY(-1px);
}

.photo {
  display: flex;
  justify-content: center;
}

.photo img {
  width: min(260px, 80vw);
  height: auto;
  aspect-ratio: 1;
  object-fit: cover;
  border-radius: @radius;
  border: 1px solid @borderColor;
  background: @surfaceColor;
}

.full-content h2 {
  margin: 2.75rem 0 1.25rem;
  border-top: 1px solid @borderColor;
  padding-top: 2rem;
}

.full-content h2:first-of-type {
  border-top: none;
  margin-top: 0;
  padding-top: 0;
}

.skills-grid {
  display: grid;
  gap: 2rem;
}

.skill-set h3 {
  font-family: 'Syne', 'Outfit', sans-serif;
  font-size: 1.1rem;
  font-weight: 700;
  margin: 0 0 1rem;
  color: @textColor;
}

.edu-list {
  display: grid;
  gap: 1.25rem;
}

.edu-item h3 {
  font-family: 'Syne', 'Outfit', sans-serif;
  font-size: 1.15rem;
  margin: 0 0 0.35rem;
}

.edu-meta {
  margin: 0;
  color: @accentColor;
  font-size: 0.9rem;
  font-weight: 500;
}

.edu-detail {
  margin: 0.35rem 0 0;
  color: @textMuted;
  font-size: 0.95rem;
}

.lang-list {
  display: grid;
  gap: 0.65rem;
  max-width: 320px;
}

.lang-item {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  padding: 0.55rem 0;
  border-bottom: 1px solid @borderColor;
}

.lang-name {
  font-weight: 500;
}

.lang-level {
  color: @textDim;
  font-size: 0.9rem;
}

@media only screen and (min-width: 780px) {
  .resume-hero {
    grid-template-columns: 1fr auto;
    gap: 3rem;
  }

  .photo {
    justify-content: flex-end;
  }

  .skills-grid {
    grid-template-columns: 1fr 1fr;
    gap: 3rem;
  }
}
</style>
