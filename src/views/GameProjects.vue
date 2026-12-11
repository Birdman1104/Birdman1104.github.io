<template>
  <div>
    <h1>Games</h1>

    <div style="margin-bottom: 30px;">
      Here are the games that I worked on which are not under NDA.
    </div>

    <ProjectsList :projects="gameProjectsData" />

    <div style="margin-top: 20px;">
      <i>* Most of the games I worked on are under NDA and cannot be shown</i>
    </div>
  </div>
</template>

<script setup lang="ts">
import ProjectsList from "@/components/ProjectsList.vue";
import gameProjectsData from "@/data/GameProjectsData";
</script>
