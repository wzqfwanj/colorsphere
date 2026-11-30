<script setup>
import { onMounted, onUnmounted, ref } from "vue";
import ColorSphere from "./components/ColorSphere.vue";
import StatsPanel from "./components/StatsPanel.vue";

const MAX_SIDE = 1200;
const MIN_SAMPLES = 200;
const MAX_SAMPLES = 8000;

const source = ref(null);
const imageName = ref("");
const points = ref([]);
const sampleCount = ref(2000);
const view = ref({ yaw: 0.62, pitch: 0.34, zoom: 1 });
const dragging = ref(false);
const error = ref("");

function clamp(value, min, max) {
  return Math.min(max, Math.max(min, value));
}

function rgbToHsl(r, g, b) {
  const rn = r / 255;
  const gn = g / 255;
  const bn = b / 255;
  const max = Math.max(rn, gn, bn);
  const min = Math.min(rn, gn, bn);
  const l = (max + min) / 2;
  if (max === min) return [0, 0, l];
  const d = max - min;
  const s = l > 0.5 ? d / (2 - max - min) : d / (max + min);
  let h;
  if (max === rn) h = (gn - bn) / d + (gn < bn ? 6 : 0);
  else if (max === gn) h = (bn - rn) / d + 2;
  else h = (rn - gn) / d + 4;
  return [h * 60, s, l];
}

async function loadFile(file) {
  error.value = "";
  if (!file || !file.type.startsWith("image/")) {
    error.value = "请选择图片文件";
    return;
  }
  try {
    const bitmap = await createImageBitmap(file);
    const scale = Math.min(1, MAX_SIDE / Math.max(bitmap.width, bitmap.height));
    const width = Math.max(1, Math.round(bitmap.width * scale));
    const height = Math.max(1, Math.round(bitmap.height * scale));
    const canvas = document.createElement("canvas");
    canvas.width = width;
    canvas.height = height;
    const ctx = canvas.getContext("2d", { willReadFrequently: true });
    ctx.drawImage(bitmap, 0, 0, width, height);
    bitmap.close?.();
    source.value = { width, height, data: ctx.getImageData(0, 0, width, height).data };
    imageName.value = file.name || "粘贴的图片";
    sample();
  } catch {
    error.value = "图片读取失败，换一张试试";
  }
}

function sample() {
  const img = source.value;
  if (!img) return;
  const want = clamp(Math.round(sampleCount.value), MIN_SAMPLES, MAX_SAMPLES);
  sampleCount.value = want;
  const total = img.width * img.height;
  const out = [];
  let guard = 0;
  while (out.length < want && guard < want * 40) {
    guard += 1;
    const idx = (Math.random() * total) | 0;
    const offset = idx * 4;
    if (img.data[offset + 3] < 250) continue;
    const r = img.data[offset];
    const g = img.data[offset + 1];
    const b = img.data[offset + 2];
    const [h, s, l] = rgbToHsl(r, g, b);
    out.push({ r, g, b, h, s, l });
  }
  points.value = out;
}

function onFileChange(event) {
  const file = event.target.files?.[0];
  if (file) loadFile(file);
  event.target.value = "";
}

function onDrop(event) {
  dragging.value = false;
  const file = event.dataTransfer?.files?.[0];
  if (file) loadFile(file);
}

function onPaste(event) {
  const list = event.clipboardData?.items;
  if (!list) return;
  for (let i = 0; i < list.length; i += 1) {
    const item = list[i];
    if (item.kind !== "file" || !item.type.startsWith("image/")) continue;
    const file = item.getAsFile();
    if (!file) continue;
    event.preventDefault();
    loadFile(file);
    return;
  }
}

function setView(name) {
  const presets = {
    free: { yaw: 0.62, pitch: 0.34, zoom: 1 },
    top: { yaw: 0, pitch: Math.PI / 2, zoom: 1 },
    front: { yaw: 0, pitch: 0, zoom: 1 },
    side: { yaw: Math.PI / 2, pitch: 0, zoom: 1 },
  };
  view.value = presets[name] ?? presets.free;
}

onMounted(() => window.addEventListener("paste", onPaste));
onUnmounted(() => window.removeEventListener("paste", onPaste));
</script>

<template>
  <main>
    <header class="head">
      <h1>色球</h1>
      <p class="sub">把图片颜色映射到 HSL 球，观察配色的对比与统一</p>
    </header>

    <div class="content">
      <div class="toolbar">
        <label class="file-btn">
          选择图片
          <input type="file" accept="image/*" @change="onFileChange" />
        </label>
        <span class="hint">或把图片拖进下方球体区域，也可以直接粘贴（Ctrl+V）</span>
        <span class="spacer"></span>
        <label class="count">
          取样
          <input v-model.number="sampleCount" type="number" :min="MIN_SAMPLES" :max="MAX_SAMPLES" step="100" />
          点
        </label>
        <button type="button" :disabled="!points.length" @click="sample">重新取样</button>
      </div>

      <div
        class="stage"
        :class="{ dragging }"
        @dragover.prevent="dragging = true"
        @dragleave.prevent="dragging = false"
        @drop.prevent="onDrop"
      >
        <ColorSphere :points="points" :view="view" @update:view="view = $event" />
        <p v-if="!points.length" class="empty">选择、拖入或粘贴（Ctrl+V）一张图片开始</p>
      </div>

      <div class="view-row">
        <button type="button" @click="setView('free')">自由</button>
        <button type="button" @click="setView('top')">顶视</button>
        <button type="button" @click="setView('front')">正视</button>
        <button type="button" @click="setView('side')">侧视</button>
        <span class="hint">拖动旋转 · 滚轮缩放</span>
        <span v-if="imageName" class="file-name">{{ imageName }}</span>
      </div>

      <p v-if="error" class="error">{{ error }}</p>

      <StatsPanel v-if="points.length" :points="points" :image-name="imageName" />
    </div>
  </main>
</template>

<style scoped>
.toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
}

.file-btn {
  display: inline-flex;
  align-items: center;
  padding: 7px 14px;
  border: 1px solid var(--line);
  border-radius: 8px;
  cursor: pointer;
}

.file-btn:hover {
  background: var(--hover);
}

.file-btn input {
  display: none;
}

.hint {
  color: var(--muted);
  font-size: 12px;
}

.spacer {
  flex: 1;
}

.count {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  color: var(--muted);
  font-size: 12px;
}

.count input {
  width: 76px;
  padding: 5px 8px;
  border: 1px solid var(--line);
  border-radius: 6px;
  background: transparent;
  color: var(--fg);
  font: inherit;
}

button {
  padding: 7px 14px;
  border: 1px solid var(--line);
  border-radius: 8px;
  background: transparent;
  color: var(--fg);
  cursor: pointer;
}

button:hover:not(:disabled) {
  background: var(--hover);
}

button:disabled {
  opacity: 0.45;
  cursor: default;
}

.stage {
  position: relative;
  overflow: hidden;
  border: 1px solid var(--line);
  border-radius: 12px;
  background: rgba(0, 0, 0, 0.12);
}

.stage.dragging {
  border-color: var(--fg);
}

.empty {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0;
  color: var(--muted);
  font-size: 13px;
  pointer-events: none;
}

.view-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  margin-top: 12px;
}

.file-name {
  overflow: hidden;
  margin-left: auto;
  color: var(--muted);
  font-size: 12px;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.error {
  margin: 12px 0 0;
  color: var(--muted);
  font-size: 12px;
}

@media (max-width: 560px) {
  .spacer {
    display: none;
  }

  .file-name {
    display: none;
  }
}
</style>
