<template>
  <div class="projects-list">
    <article
      v-for="project in projects"
      :key="project.id"
      class="project-item"
      :class="{ wide: project.isWide, high: project.isHigh }"
      role="link"
      tabindex="0"
      @click="openURL(project.url)"
      @keydown.enter="openURL(project.url)"
    >
      <div
        class="project-item-image"
        :style="{ 'background-image': 'url(' + project.iconUrl + ')' }"
      ></div>
      <div class="title-bar" :style="{ 'background-color': project.accentColor + 'E6' }">
        <div class="title-text">{{ project.name }}</div>
        <span class="open-hint" aria-hidden="true">↗</span>
      </div>
    </article>
  </div>
</template>

<script setup lang="ts">
import type ProjectData from "@/data/ProjectData";

defineProps<{
  projects: ProjectData[];
}>();

function openURL(url: string) {
  window.open(url);
}
</script>

<style scoped lang="less">
@import "../css/variables.less";

.projects-list {
  display: grid;
  gap: 1rem;
}

.project-item {
  height: 260px;
  width: 100%;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  border-radius: @radius;
  border: 1px solid @borderColor;
  background: @surfaceColor;
  outline: none;
  transition:
    border-color @duration @easeOut,
    transform @duration @easeOut,
    box-shadow @duration @easeOut;
}

.project-item:hover,
.project-item:focus-visible {
  border-color: rgba(62, 207, 142, 0.35);
  transform: translateY(-3px);
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.35);
}

.project-item-image {
  background-size: cover;
  background-position: center;
  height: 100%;
  width: 100%;
  transition: transform 0.45s @easeOut;
}

.project-item:hover .project-item-image,
.project-item:focus-visible .project-item-image {
  transform: scale(1.06);
}

.title-bar {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  padding: 0.85rem 1rem;
  backdrop-filter: blur(6px);
}

.title-text {
  font-family: 'Syne', 'Outfit', sans-serif;
  font-weight: 600;
  font-size: 0.95rem;
  line-height: 1.3;
  letter-spacing: -0.01em;
}

.open-hint {
  flex-shrink: 0;
  opacity: 0.7;
  font-size: 0.95rem;
  transition: opacity @durationFast @easeOut, transform @durationFast @easeOut;
}

.project-item:hover .open-hint {
  opacity: 1;
  transform: translate(2px, -2px);
}

@media only screen and (min-width: 620px) {
  .projects-list {
    max-width: 900px;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.15rem;
    grid-auto-rows: minmax(240px, auto);
  }

  .project-item {
    height: 100%;
    min-height: 240px;
  }

  .wide {
    grid-column-end: span 2;
  }

  .high {
    grid-row-end: span 2;
  }
}
</style>
