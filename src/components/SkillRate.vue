<template>
  <div>
    <div class="skill-name">{{ name }}</div>

    <div class="skill-rate">
      <div
        v-for="n in 5"
        :key="n"
        class="circle"
        :class="n <= rate ? 'circle-full' : 'circle-empty'"
      ></div>
    </div>
    <div class="clear"></div>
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

.clear {
  clear: both;
}

.skill-name {
  float: left;
  width: 220px;
}

.skill-rate {
  float: left;
  width: 80px;
  padding-top: 11px;
}

.circle {
  float: left;
  border-radius: 5px;
  height: 10px;
  width: 10px;
  border: 0px solid @skillRateCircleColor;
  background-color: transparent;
  opacity: 0.6;
  margin: 0px 2px;
}
.circle-full {
  background-color: @skillRateCircleColor;
}
.circle-empty {
  border-width: 1px;
  width: 8px;
  height: 8px;
}
</style>
