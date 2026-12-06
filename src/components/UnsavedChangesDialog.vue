<!--
  通用三按钮确认对话框（保存/放弃/取消）。两个复用场景：
  1. 关闭脏标签页：保存并继续 / 放弃修改 / 取消；
  2. 磁盘文件被外部修改：重新加载（丢草稿）/ 保留编辑 / 取消。
  按钮文案通过 saveLabel/discardLabel 覆盖；组件本身无状态，
  结果通过 save/discard/cancel 事件抛回 promise 化的 resolveDialog。
-->
<script setup lang="ts">
import { useI18n } from "vue-i18n";

const { t } = useI18n();

defineProps<{
  visible: boolean;
  title: string;
  message: string;
  fileName: string;
  saveLabel?: string;
  discardLabel?: string;
  cancelLabel?: string;
}>();

const emit = defineEmits<{
  (e: "save"): void;
  (e: "discard"): void;
  (e: "cancel"): void;
}>();
</script>

<template>
  <div v-if="visible" class="overlay" @click.self="emit('cancel')">
    <div class="dialog" role="dialog" aria-modal="true">
      <div class="title">{{ title }}</div>
      <div class="file" :title="fileName">{{ fileName }}</div>
      <div class="message">{{ message }}</div>
      <div class="actions">
        <button class="btn" @click="emit('cancel')">
          {{ cancelLabel || t("editor.cancel") }}
        </button>
        <button class="btn danger" @click="emit('discard')">
          {{ discardLabel || t("editor.discardAndContinue") }}
        </button>
        <button class="btn primary" @click="emit('save')">
          {{ saveLabel || t("editor.saveAndContinue") }}
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.36);
  backdrop-filter: blur(5px);
  -webkit-backdrop-filter: blur(5px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 60;
}
.dialog {
  width: min(520px, calc(100vw - 40px));
  background: var(--shell-surface);
  color: var(--fg);
  border: 1px solid var(--shell-card-border-strong);
  border-radius: var(--radius-dialog);
  box-shadow: var(--shell-float-shadow-lg);
  backdrop-filter: blur(18px);
  -webkit-backdrop-filter: blur(18px);
  padding: 22px 24px 18px;
}
.title {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 8px;
}
.file {
  font-size: 13px;
  color: var(--link);
  margin-bottom: 12px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.message {
  font-size: 13px;
  line-height: 1.7;
  color: var(--fg-muted);
  margin-bottom: 20px;
}
.actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}
.btn {
  font-size: 13px;
  padding: 6px 14px;
  border-radius: var(--radius-control);
  border: 1px solid var(--shell-card-border-strong);
  background: var(--bg-btn);
  color: var(--fg);
  cursor: pointer;
  transition: background-color 0.14s ease, transform 0.1s ease;
}
.btn:hover {
  background: var(--bg-btn-hover);
}
.btn.primary {
  background: var(--link);
  color: #fff;
  border-color: var(--link);
}
.btn.danger {
  color: var(--mdr-danger);
}
</style>
