<template>
  <section class="games-page">
    <header class="page-intro">
      <h1>Games</h1>
      <p class="lede">
        Selected work that isn’t under NDA — playables, HTML5 games, and interactive builds.
      </p>
    </header>

    <ProjectsList :projects="gameProjectsData" />

    <p class="note">
      Most of the games I worked on are under NDA and cannot be shown.
    </p>
  </section>
</template>

<script setup lang="ts">
import ProjectsList from "@/components/ProjectsList.vue";
import gameProjectsData from "@/data/GameProjectsData";
</script>

<style scoped lang="less">
@import "../css/variables.less";

.page-intro {
  margin-bottom: 2rem;
}

.lede {
  margin: 0;
  max-width: 36rem;
  color: @textMuted;
  font-size: 1.05rem;
  font-weight: 300;
}

.note {
  margin-top: 1.75rem;
  font-size: 0.9rem;
  color: @textDim;
  font-style: italic;
}
</style>
