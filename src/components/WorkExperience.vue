<template>
  <article class="work-item">
    <header class="work-header">
      <h3>{{ work.title }}</h3>
      <p class="company">{{ work.company }}</p>
      <p class="dates">{{ work.startDate }} — {{ work.endDate }}</p>
    </header>

    <div class="responsibilities">
      <p v-for="(r, i) in work.responsibilities" :key="i">{{ r }}</p>
    </div>

    <div class="tech-stack">
      <span v-for="tech in work.techStack" :key="tech" class="tech-chip">{{ tech }}</span>
    </div>
  </article>
</template>

<script setup lang="ts">
import type JobInfo from "@/data/JobInfo";

defineProps<{
  work: JobInfo;
}>();
</script>

<style scoped lang="less">
@import "../css/variables.less";

.work-item {
  padding: 1.5rem 0;
  border-bottom: 1px solid @borderColor;
}

.work-item:last-child {
  border-bottom: none;
}

.work-header {
  margin-bottom: 0.85rem;
}

h3 {
  font-family: 'Syne', 'Outfit', sans-serif;
  font-size: 1.25rem;
  font-weight: 700;
  margin: 0 0 0.25rem;
  letter-spacing: -0.02em;
}

.company {
  margin: 0;
  color: @accentColor;
  font-weight: 500;
  font-size: 0.95rem;
}

.dates {
  margin: 0.2rem 0 0;
  color: @textDim;
  font-size: 0.85rem;
  letter-spacing: 0.02em;
}

.responsibilities {
  color: @textMuted;
  margin-bottom: 1rem;
}

.responsibilities p {
  margin: 0 0 0.35rem;
}

.tech-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.tech-chip {
  display: inline-block;
  padding: 0.2rem 0.55rem;
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.02em;
  color: @textMuted;
  background: @accentSoft;
  border: 1px solid rgba(62, 207, 142, 0.2);
  border-radius: 4px;
}
</style>
