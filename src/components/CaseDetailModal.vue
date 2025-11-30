<template>
  <a-modal
    :open="visible"
    :title="caseData?.title"
    @cancel="handleClose"
    width="800px"
    :footer="null"
    class="case-detail-modal"
  >
    <div v-if="caseData" class="modal-content">
      <div class="modal-image-container">
        <img :src="caseData.image" alt="案例图片" class="modal-image" />
      </div>
      <div class="modal-details">
        <div class="modal-header">
          <component :is="caseData.icon" class="modal-icon" />
          <h2 class="modal-title">{{ caseData.title }}</h2>
        </div>
        <div class="modal-tags">
          <a-tag v-for="tag in caseData.tags" :key="tag" :color="getTagColor(tag)">
            {{ tag }}
          </a-tag>
        </div>
        <div class="modal-description" v-html="longDescriptionHtml"></div>
      </div>
    </div>
  </a-modal>
</template>

<script setup>
import { computed } from 'vue';
import { marked } from 'marked';

const props = defineProps({
  visible: {
    type: Boolean,
    required: true,
  },
  caseData: {
    type: Object,
    default: null,
  },
});

const emit = defineEmits(['close']);

const longDescriptionHtml = computed(() => {
  if (props.caseData?.longDescription) {
    // 使用 marked 库将 Markdown 格式的文本转换为 HTML
    return marked.parse(props.caseData.longDescription);
  }
  return '';
});

const getTagColor = (tag) => {
  const colors = {
    '金融': 'blue',
    '医疗': 'green',
    '工业': 'orange',
    '法律': 'purple',
    '风控': 'volcano',
    '知识图谱': 'geekblue'
  };
  return colors[tag] || 'default';
};

const handleClose = () => {
  emit('close');
};
</script>

<style scoped lang="less">
.modal-content {
  display: flex;
  gap: 24px;
}

.modal-image-container {
  flex-shrink: 0;
  width: 300px;
  .modal-image {
    width: 100%;
    height: auto;
    border-radius: 8px;
    object-fit: cover;
  }
}

.modal-details {
  flex: 1;
  min-width: 0;
}

.modal-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 12px;
  .modal-icon {
    width: 28px;
    height: 28px;
    color: var(--main-color);
  }
  .modal-title {
    font-size: 22px;
    font-weight: 600;
    margin: 0;
  }
}

.modal-tags {
  margin-bottom: 20px;
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.modal-description {
  font-size: 14px;
  line-height: 1.8;
  color: var(--gray-800);

  // 样式穿透，美化 v-html 生成的内容
  :deep(ul), :deep(ol) {
    padding-left: 20px;
    margin: 1em 0;
  }
  :deep(li) {
    margin-bottom: 0.5em;
  }
  :deep(strong) {
    color: var(--gray-900);
  }
}
</style>