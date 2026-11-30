<script setup>
import { onBeforeUnmount, onMounted, ref, watch } from "vue";

const props = defineProps({
  points: { type: Array, default: () => [] },
  view: { type: Object, required: true },
});

const emit = defineEmits(["update:view"]);

const canvas = ref(null);
let ctx = null;
let dpr = 1;
let observer = null;
let drag = null;

function clamp(value, min, max) {
  return Math.min(max, Math.max(min, value));
}

function project(x, y, z, cx, cy, radius) {
  const { yaw, pitch } = props.view;
  const cyaw = Math.cos(yaw);
  const syaw = Math.sin(yaw);
  const cp = Math.cos(pitch);
  const sp = Math.sin(pitch);
  const x1 = x * cyaw - z * syaw;
  const z1 = x * syaw + z * cyaw;
  const y2 = y * cp - z1 * sp;
  const z2 = y * sp + z1 * cp;
  return { x: cx + x1 * radius, y: cy - y2 * radius, depth: z2 };
}

function drawCircle(cx, cy, radius, r, y) {
  const steps = 72;
  ctx.beginPath();
  for (let i = 0; i <= steps; i += 1) {
    const a = (i / steps) * Math.PI * 2;
    const p = project(Math.cos(a) * r, y, Math.sin(a) * r, cx, cy, radius);
    if (i === 0) ctx.moveTo(p.x, p.y);
    else ctx.lineTo(p.x, p.y);
  }
  ctx.stroke();
}

function draw() {
  const el = canvas.value;
  if (!el || !ctx) return;
  const w = el.width / dpr;
  const h = el.height / dpr;
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  ctx.clearRect(0, 0, w, h);

  const cx = w / 2;
  const cy = h / 2;
  const radius = Math.min(w, h) * 0.42 * (props.view.zoom ?? 1);

  // 球壳：纬线
  ctx.strokeStyle = "rgba(242, 243, 245, 0.14)";
  ctx.lineWidth = 1;
  for (let lat = -0.75; lat <= 0.751; lat += 0.25) {
    const r = Math.sqrt(Math.max(0, 1 - lat * lat));
    drawCircle(cx, cy, radius, r, lat);
  }

  // 球壳：经线
  for (let lon = 0; lon < 360; lon += 30) {
    const phi = (lon * Math.PI) / 180;
    ctx.beginPath();
    for (let i = 0; i <= 48; i += 1) {
      const a = -Math.PI / 2 + (i / 48) * Math.PI;
      const y = Math.sin(a);
      const r = Math.cos(a);
      const p = project(r * Math.cos(phi), y, r * Math.sin(phi), cx, cy, radius);
      if (i === 0) ctx.moveTo(p.x, p.y);
      else ctx.lineTo(p.x, p.y);
    }
    ctx.stroke();
  }

  // 明暗轴
  ctx.strokeStyle = "rgba(242, 243, 245, 0.28)";
  ctx.beginPath();
  const top = project(0, 1, 0, cx, cy, radius);
  const bottom = project(0, -1, 0, cx, cy, radius);
  ctx.moveTo(top.x, top.y);
  ctx.lineTo(bottom.x, bottom.y);
  ctx.stroke();

  // 外轮廓
  ctx.strokeStyle = "rgba(242, 243, 245, 0.22)";
  ctx.beginPath();
  ctx.arc(cx, cy, radius, 0, Math.PI * 2);
  ctx.stroke();

  // 取样点：x/z 由色相与饱和度决定，y 由亮度决定
  const projected = props.points.map((p) => {
    const y = p.l * 2 - 1;
    const rr = p.s * Math.sqrt(Math.max(0, 1 - y * y));
    const phi = (p.h / 360) * Math.PI * 2;
    const pos = project(Math.cos(phi) * rr, y, Math.sin(phi) * rr, cx, cy, radius);
    return { ...pos, color: p };
  });
  projected.sort((a, b) => a.depth - b.depth);

  for (const item of projected) {
    const t = (item.depth + 1) / 2;
    ctx.globalAlpha = 0.4 + 0.45 * t;
    ctx.fillStyle = `rgb(${item.color.r}, ${item.color.g}, ${item.color.b})`;
    ctx.beginPath();
    ctx.arc(item.x, item.y, 1.2 + 1.1 * t, 0, Math.PI * 2);
    ctx.fill();
  }
  ctx.globalAlpha = 1;
}

function resize() {
  const el = canvas.value;
  if (!el) return;
  dpr = Math.min(2, window.devicePixelRatio || 1);
  const rect = el.getBoundingClientRect();
  el.width = Math.max(1, Math.round(rect.width * dpr));
  el.height = Math.max(1, Math.round(rect.height * dpr));
  draw();
}

function onPointerDown(event) {
  if (event.button !== 0) return;
  canvas.value.setPointerCapture?.(event.pointerId);
  drag = {
    x: event.clientX,
    y: event.clientY,
    yaw: props.view.yaw,
    pitch: props.view.pitch,
  };
}

function onPointerMove(event) {
  if (!drag) return;
  const dx = event.clientX - drag.x;
  const dy = event.clientY - drag.y;
  emit("update:view", {
    ...props.view,
    yaw: drag.yaw + dx * 0.008,
    pitch: clamp(drag.pitch + dy * 0.008, -Math.PI / 2, Math.PI / 2),
  });
}

function onPointerUp() {
  drag = null;
}

function onWheel(event) {
  const zoom = clamp((props.view.zoom ?? 1) * (event.deltaY > 0 ? 0.92 : 1.08), 0.5, 2.4);
  emit("update:view", { ...props.view, zoom });
}

onMounted(() => {
  ctx = canvas.value.getContext("2d");
  observer = new ResizeObserver(resize);
  observer.observe(canvas.value);
  resize();
});

onBeforeUnmount(() => {
  observer?.disconnect();
});

watch(() => props.points, draw);
watch(() => props.view, draw, { deep: true });
</script>

<template>
  <canvas
    ref="canvas"
    class="canvas"
    @pointerdown="onPointerDown"
    @pointermove="onPointerMove"
    @pointerup="onPointerUp"
    @pointercancel="onPointerUp"
    @wheel.prevent="onWheel"
  ></canvas>
</template>

<style scoped>
.canvas {
  display: block;
  width: 100%;
  height: clamp(320px, 56vh, 520px);
  cursor: grab;
  touch-action: none;
}

.canvas:active {
  cursor: grabbing;
}
</style>
