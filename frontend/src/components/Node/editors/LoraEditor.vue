<template>
  <div class="lora-box">
    <div class="lora-head">
      <span class="lora-title" :title="hint">{{ label }}</span>
      <button class="lora-add" type="button" @click.stop="addRow">+ 添加 LoRA</button>
    </div>

    <div v-if="!rows.length" class="lora-empty">
      {{ broken ? "原 lora_bundle 不是合法 JSON，添加后会覆盖" : "还没有 LoRA，点右上角添加" }}
    </div>

    <div
      v-for="(row, i) in rows"
      :key="i"
      class="lora-row"
      :class="{ 'is-off': !row.enabled }"
    >
      <label class="lora-switch" :class="{ 'is-on': row.enabled }" :title="row.enabled ? '已启用' : '已禁用'">
        <input
          type="checkbox"
          :checked="row.enabled"
          @change="patchRow(i, { enabled: $event.target.checked })"
          @keydown.stop
        />
        <span class="switch-track"><span class="switch-thumb" /></span>
      </label>

      <select
        class="lora-input lora-pick"
        :value="row.lora"
        @change="patchRow(i, { lora: $event.target.value })"
        @keydown.stop
      >
        <option v-if="!row.lora" value="" disabled>选择 LoRA</option>
        <option v-for="name in optionsOf(row)" :key="name" :value="name">{{ name }}</option>
      </select>

      <input
        class="lora-input lora-num"
        type="number"
        step="0.05"
        :value="row.strength"
        title="模型强度"
        @input="setStrength(i, $event.target.value)"
        @keydown.stop
      />
      <button
        class="lora-clip"
        :class="{ 'is-on': clipOpen[i] }"
        type="button"
        title="单独调整 CLIP 强度"
        @click.stop="clipOpen[i] = !clipOpen[i]"
      >
        CLIP
      </button>
      <input
        v-if="clipOpen[i]"
        class="lora-input lora-num"
        type="number"
        step="0.05"
        :value="row.strengthClip"
        title="CLIP 强度"
        @input="patchRow(i, { strengthClip: Number($event.target.value) || 0 })"
        @keydown.stop
      />

      <input
        class="lora-input lora-words"
        type="text"
        :value="row.triggerWords"
        placeholder="触发词"
        spellcheck="false"
        @input="patchRow(i, { triggerWords: $event.target.value })"
        @keydown.stop
      />

      <button class="lora-remove" type="button" title="删除这条 LoRA" @click.stop="removeRow(i)">
        <svg viewBox="0 0 24 24" width="12" height="12" aria-hidden="true">
          <path
            d="M6 6l12 12M18 6L6 18"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
          />
        </svg>
      </button>
    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, reactive } from "vue";
import { useLoras } from "../../../composables/useLoras.js";

// 值是 ND Super LoRA Loader 的 lora_bundle：JSON 字符串数组
const props = defineProps({
  label: { type: String, default: "LoRA" },
  hint: { type: String, default: "" },
  value: { type: [String, Array], default: "" },
});
const emit = defineEmits(["update"]);

const { loras, load } = useLoras();
const clipOpen = reactive({});

// 兼容后端读取的别名字段（on / strengthTwo / triggerWord），输出时统一成标准字段
function normalize(item) {
  const strength = Number(item.strength);
  const clip = Number(item.strengthClip ?? item.strengthTwo);
  const model = Number.isFinite(strength) ? strength : 1;
  return {
    ...item,
    lora: String(item.lora || ""),
    enabled: item.enabled !== undefined ? !!item.enabled : !!item.on,
    strength: model,
    strengthClip: Number.isFinite(clip) ? clip : model,
    triggerWords: String(item.triggerWords ?? item.triggerWord ?? ""),
    tag: item.tag || "General",
    autoFetched: !!item.autoFetched,
  };
}

const rows = computed(() => {
  const raw = props.value;
  if (Array.isArray(raw)) return raw.map(normalize);
  if (typeof raw !== "string" || !raw.trim()) return [];
  try {
    const parsed = JSON.parse(raw);
    return Array.isArray(parsed) ? parsed.filter((item) => item && typeof item === "object").map(normalize) : [];
  } catch {
    return [];
  }
});

// 原配置不是合法 JSON 时给个提示，避免用户以为只是没配 LoRA
const broken = computed(() => {
  const raw = props.value;
  if (typeof raw !== "string" || !raw.trim()) return false;
  try {
    return !Array.isArray(JSON.parse(raw));
  } catch {
    return true;
  }
});

function write(list) {
  emit("update", JSON.stringify(list));
}

function addRow() {
  const list = rows.value.slice();
  list.push({
    lora: "",
    enabled: true,
    strength: 1,
    strengthClip: 1,
    triggerWords: "",
    tag: "General",
    autoFetched: false,
  });
  write(list);
  load();
}

function patchRow(index, patch) {
  const list = rows.value.slice();
  if (!list[index]) return;
  list[index] = { ...list[index], ...patch };
  write(list);
}

// 强度默认联动：改模型强度时同步 CLIP，点 CLIP 按钮后才拆开
function setStrength(index, raw) {
  const num = Number(raw);
  const strength = Number.isFinite(num) ? num : 0;
  patchRow(index, clipOpen[index] ? { strength } : { strength, strengthClip: strength });
}

function removeRow(index) {
  write(rows.value.filter((_, i) => i !== index));
}

// 下拉里始终保留当前值：文件被删掉时也能看到原来的选择
function optionsOf(row) {
  if (row.lora && !loras.value.includes(row.lora)) return [row.lora, ...loras.value];
  return loras.value;
}

onMounted(load);
</script>

<style scoped>
.lora-box {
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding: 8px;
  border: 1px solid var(--c-line);
  border-radius: 10px;
  background: var(--c-input-bg);
}

.lora-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.lora-title {
  min-width: 0;
  font-size: 11px;
  color: var(--c-muted);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.lora-add {
  flex: 0 0 auto;
  height: 22px;
  padding: 0 10px;
  border: 1px solid var(--accent-yellow);
  border-radius: 999px;
  background: color-mix(in srgb, var(--accent-yellow) 16%, transparent);
  color: var(--accent-yellow);
  font-family: inherit;
  font-size: 11px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s ease, color 0.15s ease;
}

.lora-add:hover {
  background: var(--accent-yellow);
  color: var(--c-on-accent);
}

.lora-empty {
  font-size: 11px;
  color: var(--c-muted);
}

.lora-row {
  display: flex;
  align-items: center;
  gap: 6px;
}

.lora-row.is-off .lora-pick,
.lora-row.is-off .lora-num,
.lora-row.is-off .lora-words {
  opacity: 0.55;
}

.lora-pick {
  flex: 1 1 auto;
  min-width: 0;
  max-width: none;
  padding: 0 6px;
}

.lora-num {
  flex: 0 0 auto;
  width: 58px;
  padding: 0 6px;
}

.lora-words {
  flex: 1 1 120px;
  min-width: 80px;
  padding: 0 6px;
}

.lora-input {
  height: 28px;
  border: 1px solid var(--c-line);
  border-radius: 6px;
  background: var(--c-input-bg);
  color: var(--c-text);
  font-family: inherit;
  font-size: 12px;
  outline: none;
}

.lora-clip {
  flex: 0 0 auto;
  height: 22px;
  padding: 0 6px;
  border: 1px solid var(--c-line);
  border-radius: 6px;
  background: transparent;
  color: var(--c-muted);
  font-family: inherit;
  font-size: 10px;
  cursor: pointer;
}

.lora-clip.is-on {
  color: var(--c-accent);
  border-color: var(--c-accent);
}

.lora-remove {
  flex: 0 0 auto;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 22px;
  height: 22px;
  padding: 0;
  border: 0;
  border-radius: 6px;
  background: transparent;
  color: var(--c-muted);
  cursor: pointer;
}

.lora-remove:hover {
  color: var(--c-danger);
}

/* 开关：和普通节点面板里的紧凑版一致 */
.lora-switch {
  position: relative;
  display: inline-flex;
  align-items: center;
  flex: 0 0 auto;
  width: 34px;
  height: 20px;
  cursor: pointer;
}

.lora-switch input {
  position: absolute;
  inset: 0;
  margin: 0;
  opacity: 0;
  cursor: pointer;
}

.switch-track {
  box-sizing: border-box;
  display: flex;
  align-items: center;
  width: 100%;
  height: 100%;
  padding: 0 2px;
  border: 1px solid var(--c-line);
  border-radius: 999px;
  background: var(--c-input-bg);
  transition: background 0.18s ease, border-color 0.18s ease;
}

.switch-thumb {
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background: var(--c-muted-2);
  transition: transform 0.18s ease, background 0.18s ease;
}

.lora-switch.is-on .switch-track {
  border-color: var(--accent-yellow);
  background: var(--accent-yellow);
}

.lora-switch.is-on .switch-thumb {
  transform: translateX(14px);
  background: var(--c-on-accent);
}
</style>
