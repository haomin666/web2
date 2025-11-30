<template>
  <div class="case-view-container layout-container">
    <HeaderComponent title="典型案例" description="帮助你更好的了解我们。">
    </HeaderComponent>

    <div class="case-grid">
      <router-link
        v-for="caseItem in cases"
        :key="caseItem.id"
        :to="`/cases/${caseItem.id}`"
        class="case-card-link"
      >
        <a-card
          hoverable
          class="case-card"
        >
          <template #cover>
            <img alt="案例封面" :src="caseItem.image" class="case-image" />
          </template>
          <a-card-meta :title="caseItem.title">
            <template #description>
              <p class="case-description">{{ caseItem.description }}</p>
            </template>
          </a-card-meta>
          <div class="case-tags">
            <a-tag v-for="tag in caseItem.tags" :key="tag" :color="getTagColor(tag)">
              {{ tag }}
            </a-tag>
          </div>
        </a-card>
      </router-link>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import HeaderComponent from '@/components/HeaderComponent.vue';
import { Stethoscope } from 'lucide-vue-next';

// 只保留一个指向平台指南的卡片信息
const cases = ref([
  {
    id: 'platform-guide', // 新的唯一ID，确保路由能正确匹配
    title: '平台使用指南',
    description: '结合传统中医智慧与现代科技，为您提供个性化、科学的体重管理方案。我们相信，真正的健康源自身体的平衡。',
    tags: ['快速上手', '功能亮点'],
    // 选用了一个更匹配主题的封面图
    image: 'https://images.unsplash.com/photo-1551288049-bebda4e38f71?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3wzNTkyfDB8MXxzZWFyY2h8Mnx8ZGF0YSUyMHZpc3VhbGl6YXRpb258ZW58MHx8fHwxNzE2MTg4NTg0fDA&ixlib=rb-4.0.3&q=80&w=400',
    icon: Stethoscope
  },
]);

// 标签颜色函数，适配新的标签
const getTagColor = (tag) => {
  const colors = {
    '快速上手': 'blue',
    '功能亮点': 'green',
  };
  return colors[tag] || 'default';
};

</script>

<style scoped lang="less">
.case-view-container {
  padding: 0;
}

.case-grid {
  padding: 24px;
  display: grid;
  /* 调整网格布局，使其在只有一个项目时也能居中显示 */
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 24px;
  max-width: 368px; /* 限制最大宽度，使其不会变得过宽 */
  margin: 0 auto; /* 水平居中 */
}

.case-card-link {
  text-decoration: none;
}

.case-card {
  display: flex;
  flex-direction: column;
  height: 100%;
  border-radius: 12px;
  overflow: hidden;
  transition: all 0.3s ease;
  border: 1px solid #e8e8e8;

  &:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.1);
  }

  .case-image {
    height: 180px;
    object-fit: cover;
  }

  :deep(.ant-card-meta-title) {
    font-size: 18px;
    font-weight: 600;
    margin-bottom: 8px;
  }
  
  :deep(.ant-card-body) {
    flex-grow: 1;
    display: flex;
    flex-direction: column;
    padding: 20px;
  }
  
  :deep(.ant-card-meta) {
    flex-grow: 1;
  }

  .case-description {
    font-size: 14px;
    color: var(--gray-700);
    display: -webkit-box;
    -webkit-line-clamp: 3;
    -webkit-box-orient: vertical;
    overflow: hidden;
    text-overflow: ellipsis;
    min-height: 63px;
  }

  .case-tags {
    margin-top: 16px;
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }
}
</style>