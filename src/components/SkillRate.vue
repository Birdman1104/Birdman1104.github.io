<template>
  <div class="skill">
    <div class="skill-name">{{ name }}</div>
    <div class="skill-rate" :aria-label="`${rate} out of 5`">
      <div
        v-for="n in 5"
        :key="n"
        class="pip"
        :class="n <= rate ? 'pip-full' : 'pip-empty'"
      ></div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  name: string;
  rate: number;
}>();
</script>

<style scoped lang="less">
@import "../css/variables.less";

.skill {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 0.55rem;
}

.skill-name {
  width: 210px;
  flex-shrink: 0;
  font-size: 0.95rem;
  color: @textMuted;
}

.skill-rate {
  display: flex;
  gap: 4px;
}

.pip {
  width: 14px;
  height: 6px;
  border-radius: 2px;
  transition: background @durationFast @easeOut;
}

.pip-full {
  background: @accentColor;
}

.pip-empty {
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-sizing: border-box;
  height: 6px;
  width: 14px;
}

@media only screen and (max-width: 480px) {
  .skill {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.35rem;
    margin-bottom: 0.85rem;
  }

  .skill-name {
    width: auto;
  }
}
</style>
