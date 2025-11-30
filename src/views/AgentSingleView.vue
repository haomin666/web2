<template>
  <div class="agent-single-view layout-container">
    <AgentChatComponent :agent-id="agentId" :single-mode="true" />
  </div>
</template>

<script setup>
import { computed } from 'vue';
import { useRoute } from 'vue-router';
import AgentChatComponent from '@/components/AgentChatComponent.vue';

const route = useRoute();
const agentId = computed(() => route.params.agent_id);
</script>

<style lang="less" scoped>
/* 使用 layout-container 确保全屏 */
.agent-single-view {
  padding: 0; /* 移除内边距，让聊天组件占满 */
  height: 100vh;
  width: 100vw;
  display: flex; /* 使用 flex 布局让子元素撑开 */
}

/* 确保聊天组件能够撑满父容器 */
:deep(.agent-chat-component) {
  flex: 1;
}
</style>