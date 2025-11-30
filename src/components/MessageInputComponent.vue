<template>
  <div class="input-area-wrapper">
    <div v-if="imagePreviewUrl" class="image-preview-container">
      <img :src="imagePreviewUrl" class="image-preview" alt="Image preview" />
      <button @click="clearImage" class="clear-image-btn" title="移除图片">
        <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
      </button>
    </div>

    <div class="input-box" :class="[customClasses, { 'single-line': isSingleLine }]" @click="focusInput">
      <div class="expand-options">
        <a-popover v-model:open="optionsExpanded" placement="top" trigger="click">
          <template #content>
            <div class="popover-options">
              <a-upload :show-upload-list="false" :before-upload="handleBeforeUpload" accept="image/*" class="image-upload-trigger">
                <div class="opt-item"><FileImageOutlined /> 图片</div>
              </a-upload>
              <slot name="options-left"></slot>
            </div>
          </template>
          <a-button type="text" size="small" class="expand-btn">
            <template #icon><PlusOutlined :class="{ 'rotated': optionsExpanded }" /></template>
          </a-button>
        </a-popover>
      </div>

      <textarea ref="inputRef" class="user-input" :value="inputValue" @keydown="handleKeyPress" @input="handleInput" @focus="focusInput" :placeholder="placeholder" :disabled="disabled" />

      <div class="send-button-container">
        <a-tooltip :title="isLoading ? '停止回答' : '发送'">
          <a-button @click="handleSendOrStop" :disabled="sendButtonDisabled && !isLoading" type="link" class="send-button" :class="{'stop-button': isLoading}">
            <template #icon>
              <component :is="getIcon" class="send-btn"/>
            </template>
          </a-button>
        </a-tooltip>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, nextTick, watch, onBeforeUnmount } from 'vue';
import { SendOutlined, ArrowUpOutlined, LoadingOutlined, PauseOutlined, PlusOutlined, FileImageOutlined, StopOutlined } from '@ant-design/icons-vue';

const emit = defineEmits(['update:modelValue', 'send', 'keydown', 'image-selected', 'clear-image', 'stop']);

const props = defineProps({
  modelValue: { type: String, default: '' },
  placeholder: { type: String, default: '输入问题...' },
  isLoading: { type: Boolean, default: false },
  disabled: { type: Boolean, default: false },
  sendButtonDisabled: { type: Boolean, default: false },
  sendIcon: { type: String, default: 'ArrowUpOutlined' },
  customClasses: { type: Object, default: () => ({}) },
  imagePreviewUrl: { type: String, default: '' }
});

const inputRef = ref(null);
const isSingleLine = ref(true);
const optionsExpanded = ref(false);
const singleLineHeight = ref(0);
const debounceTimer = ref(null);

const handleBeforeUpload = (file) => { emit('image-selected', file); return false; };
const clearImage = () => { emit('clear-image'); };

const iconComponents = {
  'SendOutlined': SendOutlined,
  'ArrowUpOutlined': ArrowUpOutlined,
  'PauseOutlined': PauseOutlined
};

const getIcon = computed(() => {
  if (props.isLoading) return StopOutlined;
  return iconComponents[props.sendIcon] || ArrowUpOutlined;
});

const inputValue = computed({
  get: () => props.modelValue,
  set: (val) => emit('update:modelValue', val)
});

const handleKeyPress = (e) => { emit('keydown', e); };
const handleInput = (e) => { emit('update:modelValue', e.target.value); };

const handleSendOrStop = () => {
  if (props.isLoading) {
    emit('stop');
  } else {
    emit('send');
  }
};

const singleLineWidth = ref(0);

const checkLineCount = () => {
  if (!inputRef.value || singleLineHeight.value === 0) return;
  const textarea = inputRef.value;
  const content = inputValue.value;
  const hasNewlines = content.includes('\n');
  let contentExceedsWidth = false;
  if (!hasNewlines && content.trim() && singleLineWidth.value > 0) {
    const measureDiv = document.createElement('div');
    measureDiv.style.cssText = `position: absolute; visibility: hidden; white-space: nowrap; font-family: ${getComputedStyle(textarea).fontFamily}; font-size: ${getComputedStyle(textarea).fontSize}; line-height: ${getComputedStyle(textarea).lineHeight}; padding: 0; border: none; width: ${singleLineWidth.value}px;`;
    measureDiv.textContent = content;
    document.body.appendChild(measureDiv);
    contentExceedsWidth = measureDiv.scrollWidth > measureDiv.clientWidth;
    document.body.removeChild(measureDiv);
  }
  const shouldBeMultiLine = hasNewlines || contentExceedsWidth;
  isSingleLine.value = !shouldBeMultiLine;
  if (shouldBeMultiLine) {
    textarea.style.height = 'auto';
    textarea.style.height = `${Math.max(textarea.scrollHeight, singleLineHeight.value)}px`;
  } else {
    textarea.style.height = '';
  }
};

const focusInput = () => { if (inputRef.value && !props.disabled) inputRef.value.focus(); };

watch(inputValue, () => { nextTick(checkLineCount); });

onMounted(() => {
  nextTick(() => {
    if (inputRef.value) {
      singleLineHeight.value = inputRef.value.clientHeight;
      singleLineWidth.value = inputRef.value.clientWidth;
      checkLineCount();
      inputRef.value.focus();
    }
  });
});

onBeforeUnmount(() => { if (debounceTimer.value) clearTimeout(debounceTimer.value); });
</script>

<style lang="less" scoped>
.input-area-wrapper { width: 100%; }
.image-preview-container { position: relative; display: inline-block; margin-bottom: 8px; border: 1px solid var(--gray-200); padding: 4px; border-radius: 8px; background: white; }
.image-preview { max-height: 80px; border-radius: 6px; display: block; }
.clear-image-btn { position: absolute; top: -10px; right: -10px; background: white; border: 1px solid var(--gray-300); border-radius: 50%; width: 22px; height: 22px; cursor: pointer; display: flex; align-items: center; justify-content: center; font-size: 16px; line-height: 1; padding: 0; box-shadow: 0 1px 3px rgba(0,0,0,0.1); color: #555; transition: all 0.2s ease; &:hover { transform: scale(1.1); color: #000; } }
.input-box { display: grid; width: 100%; margin: 0 auto; border: 1px solid var(--gray-200); border-radius: 0.8rem; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05); transition: all 0.3s ease; gap: 8px; background: white; padding: 0.8rem 0.75rem 0.6rem 0.75rem; grid-template-columns: auto 1fr; grid-template-rows: auto auto; grid-template-areas: "input input" "options send"; .expand-options { justify-self: start; } .send-button-container { justify-self: end; } &.single-line { padding: 0.75rem 0.75rem; grid-template-columns: auto 1fr auto; grid-template-rows: 1fr; grid-template-areas: "options input send"; align-items: center; .user-input { min-height: 24px; height: 24px; align-self: center; white-space: nowrap; overflow: hidden; } .expand-options, .send-button-container { align-self: center; } } }
.expand-options { grid-area: options; display: flex; align-items: center; }
.user-input { grid-area: input; width: 100%; padding: 0; background-color: transparent; border: none; margin: 0; color: #222222; font-size: 15px; outline: none; resize: none; line-height: 1.5; font-family: inherit; min-height: 44px; max-height: 200px; &:focus { outline: none; box-shadow: none; } &::placeholder { color: #888888; } }
.send-button-container { grid-area: send; display: flex; align-items: center; justify-content: center; }
.expand-btn { width: 24px; height: 24px; border-radius: 50%; display: flex; align-items: center; justify-content: center; color: var(--gray-600); transition: all 0.2s ease; &:hover { background-color: var(--gray-100); color: var(--main-500); } .anticon { font-size: 12px; transition: transform 0.2s ease; &.rotated { transform: rotate(45deg); } } }
.popover-options { min-width: 120px; max-width: 300px; .opt-item { border-radius: 6px; border: 1px solid var(--gray-300); padding: 8px 12px; cursor: pointer; font-size: 14px; color: var(--gray-700); transition: all 0.2s ease; margin: 0; display: block; text-align: center; &:hover { background-color: var(--main-10); color: var(--main-color); border-color: var(--main-color); } } }
.send-button.ant-btn-icon-only { height: 32px; width: 32px; cursor: pointer; background-color: var(--main-500); border-radius: 50%; border: none; transition: all 0.2s ease; box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1); color: white; padding: 0; display: flex; align-items: center; justify-content: center; font-size: 14px; &:hover { background-color: var(--main-color); box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15); color: white; } &:active { transform: translateY(0); box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1); } &:disabled { background-color: var(--gray-400); cursor: not-allowed; transform: none; box-shadow: none; } &.stop-button { background-color: #fff; border: 1px solid var(--gray-300); color: var(--gray-700); &:hover { background-color: #f87171; border-color: #ef4444; color: white; } } }
@media (max-width: 520px) { .input-box { border-radius: 15px; padding: 0.625rem 0.875rem; } }
</style>