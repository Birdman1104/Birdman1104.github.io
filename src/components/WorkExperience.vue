<template>
  <div>
    <div class="projects-list">
      <h2>{{ work.title }} - {{ work.company }}</h2>
      <h4>{{ work.startDate }} - {{ work.endDate }}</h4>
      <div>
        <span v-for="(r, i) in work.responsibilities" :key="i">{{ r }}<br /></span>
      </div>

      <div class="tech-stack">
        <p>Tech Stack: {{ work.techStack.join(", ") }}</p>
      </div>
    </div>

    <hr />
  </div>
</template>

<script setup lang="ts">
import type JobInfo from "@/data/JobInfo";

defineProps<{
  work: JobInfo;
}>();
</script>

<style scoped>
.tech-stack {
  font-style: italic;
}

h2 {
  margin-bottom: 0px;
  margin-top: 15px;
}
h4 {
  margin-top: 3px;
  margin-bottom: 3px;
}
</style>

