<script setup>
import { ref, reactive, onMounted, useTemplateRef, computed } from 'vue'
import { RouterLink, RouterView, useRoute } from 'vue-router'
import {
  GithubOutlined,
  ExclamationCircleOutlined,
} from '@ant-design/icons-vue'
import { Bot, Waypoints, LibraryBig, Settings, FolderKanban } from 'lucide-vue-next';
import { onLongPress } from '@vueuse/core'

import { useConfigStore } from '@/stores/config'
import { useDatabaseStore } from '@/stores/database'
import { useInfoStore } from '@/stores/info'
import UserInfoComponent from '@/components/UserInfoComponent.vue'
import DebugComponent from '@/components/DebugComponent.vue'
import { useUserStore } from '@/stores/user'
import { useAgentStore } from '@/stores/agent'

const configStore = useConfigStore()
const databaseStore = useDatabaseStore()
const infoStore = useInfoStore()
const userStore = useUserStore()
const agentStore = useAgentStore()

const layoutSettings = reactive({
  showDebug: false,
  useTopBar: false, // 是否使用顶栏
})

const githubStars = ref(0)
const isLoadingStars = ref(false)
const showDebugModal = ref(false)
const htmlRefHook = useTemplateRef('htmlRefHook')

onLongPress(
  htmlRefHook,
  () => {
    console.log('long press')
    showDebugModal.value = true
  },
  {
    delay: 1000,
    modifiers: {
      prevent: true
    }
  }
)

const handleDebugModalClose = () => {
  showDebugModal.value = false
}

const getRemoteConfig = () => {
  configStore.refreshConfig()
}

const getRemoteDatabase = () => {
  databaseStore.getDatabaseInfo()
}

const fetchGithubStars = async () => {
  try {
    isLoadingStars.value = true
    const response = await fetch('https://api.github.com/repos/xerrors/Yuxi-Know')
    const data = await response.json()
    githubStars.value = data.stargazers_count
  } catch (error) {
    console.error('获取GitHub stars失败:', error)
  } finally {
    isLoadingStars.value = false
  }
}

onMounted(async () => {
  await infoStore.loadInfoConfig()
  getRemoteConfig()
  getRemoteDatabase()
  // fetchGithubStars() // 注释掉 GitHub Stars 获取
})

const route = useRoute()
console.log(route)

const mainList = computed(() => {
  const allItems = [
    {
      name: '智能体',
      path: '/agent',
      icon: Bot,
      activeIcon: Bot,
      adminOnly: true
    },
    {
      name: '图谱',
      path: '/graph',
      icon: Waypoints,
      activeIcon: Waypoints,
      adminOnly: true
    },
    {
      name: '知识库',
      path: '/database',
      icon: LibraryBig,
      activeIcon: LibraryBig,
      adminOnly: true
    },
    {
      name: '平台使用指南',
      path: '/cases',
      icon: FolderKanban,
      activeIcon: FolderKanban,
      adminOnly: false
    }
  ];

  return allItems.filter(item => {
    if (userStore.isAdmin) {
      return true;
    }
    return !item.adminOnly || item.path === '/agent';
  }).map(item => {
    if (item.path === '/agent' && !userStore.isAdmin) {
      const targetAgentId = agentStore.defaultAgentId || Object.keys(agentStore.agents)[0] || '';
      return {
        ...item,
        path: `/agent/${targetAgentId}`
      };
    }
    return item;
  });
});
</script>

<template>
  <div class="app-layout" :class="{ 'use-top-bar': layoutSettings.useTopBar }">
    <div class="header" :class="{ 'top-bar': layoutSettings.useTopBar }">
      <div class="logo circle">
        <router-link to="/">
          <img :src="infoStore.organization.avatar">
        </router-link>
      </div>
      <div class="nav">
        <template v-for="(item, index) in mainList" :key="index">
          <RouterLink
            :to="item.path"
            v-show="!item.hidden"
            class="nav-item"
            active-class="active">
            <component class="icon" :is="route.path.startsWith(item.path) ? item.activeIcon : item.icon" size="22"/>
            <span class="text">{{item.name}}</span>
          </RouterLink>
        </template>
      </div>
      <div
        ref="htmlRefHook"
        class="fill debug-trigger"
      ></div>

      <!-- GitHub 链接已注释 -->
      <!--
      <div class="github nav-item">
        <a-tooltip placement="right">
          <template #title>欢迎 Star</template>
          <a href="https://github.com/xerrors/Yuxi-Know" target="_blank" class="github-link">
            <GithubOutlined class="icon" style="color: #222;"/>
            <span v-if="githubStars > 0" class="github-stars">
              <span class="star-count">{{ (githubStars / 1000).toFixed(1) }}k</span>
            </span>
          </a>
        </a-tooltip>
      </div>
      -->

      <div class="nav-item user-info">
        <a-tooltip placement="right">
          <template #title>用户信息</template>
          <UserInfoComponent />
        </a-tooltip>
      </div>

      <RouterLink class="nav-item setting" to="/setting" active-class="active">
        <a-tooltip placement="right">
          <template #title>设置</template>
          <Settings />
        </a-tooltip>
      </RouterLink>
    </div>
    
    <!-- 已移除 header-mobile 部分 -->
    
    <router-view v-slot="{ Component, route }" id="app-router-view">
      <keep-alive v-if="route.meta.keepAlive !== false">
        <component :is="Component" />
      </keep-alive>
      <component :is="Component" v-else />
    </router-view>

    <a-modal
      v-model:open="showDebugModal"
      title="调试面板"
      width="90%"
      :footer="null"
      @cancel="handleDebugModalClose"
      :maskClosable="true"
      :destroyOnClose="true"
      class="debug-modal"
    >
      <DebugComponent />
    </a-modal>
  </div>
</template>

<style lang="less" scoped>
// Less 变量定义
@header-width: 60px;

.app-layout {
  display: flex;
  flex-direction: row;
  width: 100%;
  height: 100vh;
  min-width: var(--min-width);

  .debug-panel {
    position: absolute;
    z-index: 100;
    right: 0;
    bottom: 50px;
    border-radius: 20px 0 0 20px;
    cursor: pointer;
  }
}

div.header, #app-router-view {
  height: 100%;
  max-width: 100%;
  user-select: none;
}

#app-router-view {
  flex: 1 1 auto;
  overflow-y: auto;
}

.header {
  display: flex;
  flex-direction: column;
  flex: 0 0 @header-width;
  justify-content: flex-start;
  align-items: center;
  background-color: var(--main-10);
  height: 100%;
  width: @header-width;
  border-right: 1px solid var(--gray-100);

  .nav {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    position: relative;
    gap: 16px;
  }

  .debug-trigger {
    position: relative;
    height: 100%;
    width: 100%;
    min-height: 20px;
    flex-grow: 1;
  }

  .logo {
    width: 34px;
    height: 34px;
    margin: 12px 0 20px 0;

    img {
      width: 100%;
      height: 100%;
      border-radius: 4px;
    }

    & > a {
      text-decoration: none;
      font-size: 24px;
      font-weight: bold;
      color: #333;
    }
  }

  .nav-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    width: 52px;
    padding: 4px;
    padding-top: 10px;
    border: 1px solid transparent;
    border-radius: 8px;
    background-color: transparent;
    color: #222;
    font-size: 20px;
    transition: background-color 0.2s ease-in-out;
    margin: 0;
    text-decoration: none;
    cursor: pointer;

    &.github {
      padding: 10px 12px;
      &:hover {
        background-color: transparent;
        border: 1px solid transparent;
      }

      .github-link {
        display: flex;
        flex-direction: column;
        align-items: center;
        color: inherit;
      }

      .github-stars {
        display: flex;
        align-items: center;
        font-size: 12px;
        margin-top: 4px;

        .star-count {
          font-weight: 600;
        }
      }
    }

    &.api-docs {
      padding: 10px 12px;
    }
    &.active {
      text-shadow: 0 0 15px var(--main-300);
      font-weight: bold;
      color: var(--main-color);
    }

    &.warning {
      color: red;
    }

    &:hover {
      color: var(--main-color);
    }

    .text {
      font-size: 12px;
      margin-top: 4px;
      text-align: center;
    }
  }

  .setting {
    width: auto;
    font-size: 20px;
    color: #333;
    margin-bottom: 8px;
    padding: 16px 12px;

    &:hover {
      cursor: pointer;
    }
  }
}

/* 移除了 @media (max-width: 520px) 的相关样式 */
@media (max-width: 520px) {
  /* 可以在这里为非常小的屏幕保留一些必要的调整，但移除了header-mobile */
  .app-layout .chat-box::webkit-scrollbar {
    width: 0;
  }
}

.app-layout.use-top-bar {
  flex-direction: column;
}

.header.top-bar {
  flex-direction: row;
  flex: 0 0 50px;
  width: 100%;
  height: 50px;
  border-right: none;
  border-bottom: 1px solid var(--main-40);
  background-color: var(--main-20);
  padding: 0 20px;
  gap: 24px;

  .logo {
    width: fit-content;
    height: 28px;
    margin-right: 16px;
    display: flex;
    align-items: center;

    a {
      display: flex;
      align-items: center;
      text-decoration: none;
      color: inherit;
    }

    img {
      width: 28px;
      height: 28px;
      margin-right: 8px;
    }

  }

  .nav {
    flex-direction: row;
    height: auto;
    gap: 20px;
  }

  .nav-item {
    flex-direction: row;
    width: auto;
    padding: 4px 16px;
    margin: 0;

    .icon {
      margin-right: 8px;
      font-size: 15px;
      border: none;
      outline: none;

      &:focus, &:active {
        border: none;
        outline: none;
      }
    }

    .text {
      margin-top: 0;
      font-size: 15px;
    }

    &.github, &.setting {
      padding: 8px 12px;

      .icon {
        margin-right: 0;
        font-size: 18px;
      }

      &.active {
        color: var(--main-color);
      }
    }

    &.github {
      a {
        display: flex;
        align-items: center;
      }

      .github-stars {
        display: flex;
        align-items: center;
        margin-left: 6px;

        .star-icon {
          color: #f0a742;
          font-size: 14px;
          margin-right: 2px;
        }
      }
    }
  }
}
</style>