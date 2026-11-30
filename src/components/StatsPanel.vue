<script setup>
import { computed } from "vue";

const props = defineProps({
  points: { type: Array, default: () => [] },
  imageName: { type: String, default: "" },
});

function percentile(sorted, q) {
  if (!sorted.length) return 0;
  const i = Math.min(sorted.length - 1, Math.max(0, Math.round((sorted.length - 1) * q)));
  return sorted[i];
}

const stats = computed(() => {
  const points = props.points;
  if (!points.length) return null;

  const light = points.map((p) => p.l).sort((a, b) => a - b);
  const sat = points.map((p) => p.s).sort((a, b) => a - b);
  const hues = points.map((p) => p.h).sort((a, b) => a - b);

  const lLow = percentile(light, 0.05);
  const lHigh = percentile(light, 0.95);
  const lSpan = lHigh - lLow;
  const sMedian = percentile(sat, 0.5);

  // 色相跨度：360° 减去最大空档
  let gap = 0;
  for (let i = 0; i < hues.length; i += 1) {
    const cur = hues[i];
    const next = i === hues.length - 1 ? hues[0] + 360 : hues[i + 1];
    gap = Math.max(gap, next - cur);
  }
  const hSpan = Math.max(0, 360 - gap);

  const lightLevel = lSpan >= 0.6 ? "强" : lSpan >= 0.35 ? "中" : "弱";
  const satLevel = sMedian >= 0.5 ? "高" : sMedian >= 0.28 ? "中" : "低";
  const hueLevel = hSpan >= 150 ? "强" : hSpan >= 60 ? "中" : "弱";

  return {
    lLow,
    lHigh,
    lightLevel,
    satLevel,
    hueLevel,
    sMedian,
    hSpan,
  };
});
</script>

<template>
  <section v-if="stats" class="panel" aria-label="配色统计">
    <h2>统计</h2>
    <dl class="rows">
      <div class="row">
        <dt>亮度对比</dt>
        <dd>{{ stats.lightLevel }}（L {{ stats.lLow.toFixed(2) }}–{{ stats.lHigh.toFixed(2) }}）</dd>
      </div>
      <div class="row">
        <dt>饱和度</dt>
        <dd>{{ stats.satLevel }}（中位 {{ stats.sMedian.toFixed(2) }}）</dd>
      </div>
      <div class="row">
        <dt>色相跨度</dt>
        <dd>{{ stats.hueLevel }}（约 {{ Math.round(stats.hSpan) }}°）</dd>
      </div>
      <div class="row">
        <dt>取样</dt>
        <dd>{{ points.length }} 点</dd>
      </div>
      <div v-if="imageName" class="row">
        <dt>图片</dt>
        <dd class="name">{{ imageName }}</dd>
      </div>
    </dl>
    <p class="note">只反映颜色分布，不反映面积与构图。</p>
  </section>
</template>

<style scoped>
.panel {
  margin-top: 24px;
  padding-top: 16px;
  border-top: 1px solid var(--line);
}

h2 {
  margin: 0 0 10px;
  font-size: 13px;
  font-weight: 600;
  color: var(--muted);
  letter-spacing: 0.08em;
}

.rows {
  margin: 0;
  border-top: 1px solid var(--line);
}

.row {
  display: flex;
  justify-content: space-between;
  gap: 16px;
  padding: 9px 2px;
  border-bottom: 1px solid var(--line);
}

dt {
  color: var(--muted);
  font-size: 12px;
}

dd {
  margin: 0;
  text-align: right;
  font-size: 13px;
}

.name {
  overflow: hidden;
  max-width: 60%;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.note {
  margin: 10px 0 0;
  color: var(--muted);
  font-size: 12px;
}
</style>
