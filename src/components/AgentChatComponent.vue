<template>
  <div class="chat-container" ref="chatContainerRef">
    <ChatSidebarComponent
      :current-chat-id="currentChatId"
      :chats-list="chatsList"
      :is-sidebar-open="uiState.isSidebarOpen"
      :is-initial-render="uiState.isInitialRender"
      :single-mode="props.singleMode"
      :agents="agents"
      :selected-agent-id="currentAgentId"
      @create-chat="createNewChat"
      @select-chat="selectChat"
      @delete-chat="deleteChat"
      @rename-chat="renameChat"
      @toggle-sidebar="toggleSidebar"
      @open-agent-modal="openAgentModal"
      :class="{
        'floating-sidebar': isMediumContainer,
        'sidebar-open': uiState.isSidebarOpen,
        'no-transition': uiState.isInitialRender,
        'collapsed': isMediumContainer && !uiState.isSidebarOpen
      }"
    />
    <div class="sidebar-backdrop" v-if="uiState.isSidebarOpen && isMediumContainer" @click="toggleSidebar"></div>
    <div class="chat">
      <div class="chat-header">
        <div class="header__left">
          <slot name="header-left" class="nav-btn"></slot>
          <div class="toggle-sidebar nav-btn" @click="toggleSidebar">
            <PanelLeftOpen size="20" color="var(--gray-800)" class="icon"/>
          </div>
        </div>
        <div class="header__center" @mouseenter="uiState.showRenameButton = true" @mouseleave="uiState.showRenameButton = false">
          <div @click="logConversationInfo" class="center-title">
            {{ currentThread?.title || '新对话' }}
          </div>
          <div class="rename-button" v-if="currentChatId" :class="{ 'visible': uiState.showRenameButton }" @click="handleRenameChat">
            <EditOutlined style="font-size: 14px; color: var(--gray-600);"/>
          </div>
          <slot name="header-center"></slot>
        </div>
        <div class="header__right">
          <div class="newchat nav-btn" @click="createNewChat" :disabled="isProcessing">
            <MessageSquarePlus size="20" color="var(--gray-800)" class="icon"/>
          </div>
          <slot name="header-right"></slot>
        </div>
      </div>

      <div v-if="isLoadingThreads || isLoadingMessages" class="chat-loading">
        <LoadingOutlined />
        <span>正在加载历史记录...</span>
      </div>

      <div v-else-if="!conversations.length" class="chat-examples">
        <img v-if="currentAgentMetadata?.icon" class="agent-icons" :src="currentAgentMetadata?.icon" alt="智能体图标" />
        <div v-else style="margin-bottom: 150px"></div>
        <h1>您好，我是您的专属中医体重管理助手，可以为您提供定制的饮食和运动方案。</h1>
        
        <div class="inputer-init">
          <MessageInputComponent
            v-model="userInput"
            :is-loading="isProcessing"
            :disabled="!currentAgent"
            :send-button-disabled="sendButtonDisabled"
            placeholder="输入问题，或上传图片..."
            @send="handleSendMessage"
            @keydown="handleKeyDown"
            @image-selected="handleImageSelected"
            :image-preview-url="selectedImagePreviewUrl"
            @clear-image="clearSelectedImage"
            @stop="handleStop"
          />
          <div class="disclaimer-and-feedback">
            <p class="note">内容由AI生成，仅供参考，如需详细信息，请咨询专业医生</p>
            <a href="https://v.wjx.cn/vm/OdJiMLC.aspx" target="_blank" class="feedback-link">问题反馈</a>
          </div>
        </div>
      </div>
      <div class="chat-box" ref="messagesContainer">
        <div class="conv-box" v-for="(conv, index) in conversations" :key="index">
          <AgentMessageComponent
            v-for="(message, msgIndex) in conv.messages"
            :message="message"
            :key="msgIndex"
            :is-processing="isProcessing && conv.status === 'streaming' && msgIndex === conv.messages.length - 1"
            :show-refs="showMsgRefs(message)"
            @retry="retryMessage(message)"
          >
          </AgentMessageComponent>
          <RefsComponent
            v-if="getLastMessage(conv) && conv.status !== 'streaming'"
            :message="getLastMessage(conv)"
            :show-refs="['model', 'copy']"
            :is-latest-message="false"
          />
        </div>
        <div class="generating-status" v-if="isProcessing && conversations.length > 0">
          <div class="generating-indicator">
            <div class="loading-dots">
              <div></div>
              <div></div>
              <div></div>
            </div>
            <span class="generating-text">正在生成回复...</span>
          </div>
        </div>
      </div>
      <div class="bottom">
        <div class="message-input-wrapper" v-if="conversations.length > 0">
          <MessageInputComponent
            v-model="userInput"
            :is-loading="isProcessing"
            :disabled="!currentAgent"
            :send-button-disabled="sendButtonDisabled"
            placeholder="输入问题，或上传图片..."
            @send="handleSendMessage"
            @keydown="handleKeyDown"
            @image-selected="handleImageSelected"
            :image-preview-url="selectedImagePreviewUrl"
            @clear-image="clearSelectedImage"
            @stop="handleStop"
          />
          <div class="bottom-actions">
            <div class="disclaimer-and-feedback">
              <p class="note">内容由AI生成，仅供参考，如需详细信息，请咨询专业医生</p>
              <a href="https://v.wjx.cn/vm/OdJiMLC.aspx" target="_blank" class="feedback-link">问题反馈</a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, watch, nextTick, computed, onUnmounted, h } from 'vue';
import { ShareAltOutlined, LoadingOutlined, EditOutlined } from '@ant-design/icons-vue';
import { message, Modal } from 'ant-design-vue';
import MessageInputComponent from '@/components/MessageInputComponent.vue'
import AgentMessageComponent from '@/components/AgentMessageComponent.vue'
import ChatSidebarComponent from '@/components/ChatSidebarComponent.vue'
import RefsComponent from '@/components/RefsComponent.vue'
import { PanelLeftOpen, MessageSquarePlus, Stethoscope, MessageSquareWarning } from 'lucide-vue-next';
import { ChatExporter } from '@/utils/chatExporter';
import { handleChatError, handleValidationError } from '@/utils/errorHandler';
import { ScrollController } from '@/utils/scrollController';
import { AgentValidator } from '@/utils/agentValidator';
import { useAgentStore } from '@/stores/agent';
import { storeToRefs } from 'pinia';
import { MessageProcessor } from '@/utils/messageProcessor';
import { agentApi, threadApi } from '@/apis';

const userInput = ref('');
const selectedImageFile = ref(null);
const selectedImagePreviewUrl = ref('');

const clearSelectedImage = () => {
  selectedImageFile.value = null;
  if (selectedImagePreviewUrl.value) {
    URL.revokeObjectURL(selectedImagePreviewUrl.value);
  }
  selectedImagePreviewUrl.value = '';
};

const props = defineProps({
  state: { type: Object, default: () => ({}) },
  agentId: { type: String, default: '' },
  singleMode: { type: Boolean, default: true }
});
const emit = defineEmits(['open-config', 'open-agent-modal']);

const agentStore = useAgentStore();
const { agents, selectedAgentId, defaultAgentId } = storeToRefs(agentStore);

const handleImageSelected = async (file) => {
  if (isProcessing.value) { message.warning('正在处理上一条消息，请稍候'); return; }
  selectedImageFile.value = file;
  if (selectedImagePreviewUrl.value) URL.revokeObjectURL(selectedImagePreviewUrl.value);
  selectedImagePreviewUrl.value = URL.createObjectURL(file);
};

const handleExampleClick = (question) => {
  if (question.isLink) {
    window.open(question.link, '_blank');
  } else {
    userInput.value = question.text;
    nextTick(() => {
      handleSendMessage();
    });
  }
};

const exampleQuestions = computed(() => {
  const examplesFromMeta = (currentAgentMetadata.value?.examples || []).map((text, index) => ({
    id: `meta-${index}`,
    text: text,
    isLink: false
  }));
  return examplesFromMeta;
});

const chatState = reactive({ currentThreadId: null, isLoadingThreads: false, isLoadingMessages: false, creatingNewChat: false, threadStates: {} });
const threads = ref([]);
const threadMessages = ref({});
const uiState = reactive({ ...props.state, isSidebarOpen: localStorage.getItem('chat_sidebar_open') !== 'false', isInitialRender: true, showRenameButton: false, containerWidth: 0 });

const currentAgentId = computed(() => props.singleMode ? (props.agentId || defaultAgentId.value) : selectedAgentId.value);
const currentAgentMetadata = computed(() => agentStore?.metadata?.[currentAgentId.value] || {});
const currentAgentName = computed(() => currentAgentMetadata.value?.name || currentAgent.value?.name || '智能体');
const currentAgent = computed(() => agents.value[currentAgentId.value] || null);
const chatsList = computed(() => threads.value || []);
const currentChatId = computed(() => chatState.currentThreadId);
const currentThread = computed(() => currentChatId.value ? (threads.value.find(thread => thread.id === currentChatId.value) || null) : null);
const currentThreadMessages = computed(() => threadMessages.value[currentChatId.value] || []);
const currentThreadState = computed(() => getThreadState(currentChatId.value));
const onGoingConvMessages = computed(() => { const threadState = currentThreadState.value; if (!threadState || !threadState.onGoingConv) return []; const msgs = Object.values(threadState.onGoingConv.msgChunks).map(MessageProcessor.mergeMessageChunk); return msgs.length > 0 ? MessageProcessor.convertToolResultToMessages(msgs).filter(msg => msg.type !== 'tool') : []; });
const conversations = computed(() => { const historyConvs = MessageProcessor.convertServerHistoryToMessages(currentThreadMessages.value); if (onGoingConvMessages.value.length > 0) { const onGoingConv = { messages: onGoingConvMessages.value, status: 'streaming' }; return [...historyConvs, onGoingConv]; } return historyConvs; });
const isLoadingThreads = computed(() => chatState.isLoadingThreads);
const isLoadingMessages = computed(() => chatState.isLoadingMessages);
const isStreaming = computed(() => currentThreadState.value?.isStreaming || false);
const isProcessing = computed(() => isStreaming.value || chatState.creatingNewChat);
const isSmallContainer = computed(() => uiState.containerWidth <= 520);
const isMediumContainer = computed(() => uiState.containerWidth <= 768);

const handleStop = () => { const threadState = getThreadState(currentChatId.value); if (threadState && threadState.streamAbortController) { threadState.streamAbortController.abort(); message.info('已停止生成'); } };
const sendButtonDisabled = computed(() => { if (isProcessing.value) { return false; } return (!userInput.value.trim() && !selectedImageFile.value) || !currentAgent.value; });

const chatContainerRef = ref(null);
const scrollController = new ScrollController('.chat');
let resizeObserver = null;
onMounted(() => { nextTick(() => { if (chatContainerRef.value) { uiState.containerWidth = chatContainerRef.value.offsetWidth; resizeObserver = new ResizeObserver(entries => { for (let entry of entries) uiState.containerWidth = entry.contentRect.width; }); resizeObserver.observe(chatContainerRef.value); } const chatContainer = document.querySelector('.chat'); if (chatContainer) chatContainer.addEventListener('scroll', scrollController.handleScroll, { passive: true }); }); setTimeout(() => { uiState.isInitialRender = false; }, 300); });
onUnmounted(() => { if (selectedImagePreviewUrl.value) URL.revokeObjectURL(selectedImagePreviewUrl.value); if (resizeObserver) resizeObserver.disconnect(); scrollController.cleanup(); resetOnGoingConv(); });

const getThreadState = (threadId) => { if (!threadId) return null; if (!chatState.threadStates[threadId]) { chatState.threadStates[threadId] = { isStreaming: false, streamAbortController: null, onGoingConv: { msgChunks: {} } }; } return chatState.threadStates[threadId]; };
const cleanupThreadState = (threadId) => { if (!threadId) return; const threadState = chatState.threadStates[threadId]; if (threadState) { threadState.streamAbortController?.abort(); delete chatState.threadStates[threadId]; } };
const resetOnGoingConv = (threadId = null) => { const targetThreadId = threadId || currentChatId.value; if (targetThreadId) { const threadState = getThreadState(targetThreadId); if (threadState) { threadState.streamAbortController?.abort(); threadState.streamAbortController = null; threadState.onGoingConv = { msgChunks: {} }; } } else { Object.keys(chatState.threadStates).forEach(cleanupThreadState); } };
const _processStreamChunk = (chunk, threadId) => {
  const { status, msg, request_id, message: errorMessage } = chunk;
  const threadState = getThreadState(threadId);
  if (!threadState) return;
  switch (status) {
    case 'init':
      threadState.onGoingConv.msgChunks[request_id] = [msg];
      break;
    case 'loading':
      if (msg.id) {
        if (!threadState.onGoingConv.msgChunks[msg.id]) threadState.onGoingConv.msgChunks[msg.id] = [];
        threadState.onGoingConv.msgChunks[msg.id].push(msg);
      }
      break;
    case 'error':
      handleChatError({ message: errorMessage }, 'stream');
      if (threadState) {
        threadState.isStreaming = false;
        const errorMsgChunk = { id: 'ai-error-' + Date.now(), type: 'ai', role: 'assistant', content: chunk.message || 'An error occurred', isError: true };
        if (threadState.onGoingConv?.msgChunks) threadState.onGoingConv.msgChunks[errorMsgChunk.id] = [errorMsgChunk];
        threadState.streamAbortController?.abort();
        threadState.streamAbortController = null;
      }
      break;
    case 'finished':
      fetchThreadMessages({ agentId: currentAgentId.value, threadId });
      resetOnGoingConv(threadId);
      break;
  }
};
const fetchThreads = async (agentId = null) => {
  const targetAgentId = agentId || currentAgentId.value;
  if (!targetAgentId) return;
  chatState.isLoadingThreads = true;
  try {
    threads.value = await threadApi.getThreads(targetAgentId) || [];
  } catch (error) {
    console.error('Failed to fetch threads:', error);
    handleChatError(error, 'fetch');
    throw error;
  } finally {
    chatState.isLoadingThreads = false;
  }
};
const createThread = async (agentId, title = '新的对话') => {
  if (!agentId) return null;
  chatState.isCreatingThread = true;
  try {
    const thread = await threadApi.createThread(agentId, title);
    if (thread) {
      threads.value.unshift(thread);
      threadMessages.value[thread.id] = [];
    }
    return thread;
  } catch (error) {
    console.error('Failed to create thread:', error);
    handleChatError(error, 'create');
    throw error;
  } finally {
    chatState.isCreatingThread = false;
  }
};
const deleteThread = async (threadId) => {
  if (!threadId) return;
  chatState.isDeletingThread = true;
  try {
    await threadApi.deleteThread(threadId);
    threads.value = threads.value.filter(thread => thread.id !== threadId);
    delete threadMessages.value[threadId];
    if (chatState.currentThreadId === threadId) chatState.currentThreadId = null;
  } catch (error) {
    console.error('Failed to delete thread:', error);
    handleChatError(error, 'delete');
    throw error;
  } finally {
    chatState.isDeletingThread = false;
  }
};
const updateThread = async (threadId, title) => {
  if (!threadId || !title) return;
  chatState.isRenamingThread = true;
  try {
    await threadApi.updateThread(threadId, title);
    const thread = threads.value.find(t => t.id === threadId);
    if (thread) thread.title = title;
  } catch (error) {
    console.error('Failed to update thread:', error);
    handleChatError(error, 'update');
    throw error;
  } finally {
    chatState.isRenamingThread = false;
  }
};
const fetchThreadMessages = async ({ agentId, threadId }) => {
  if (!threadId || !agentId) return;
  try {
    const response = await agentApi.getAgentHistory(agentId, threadId);
    threadMessages.value[threadId] = response.history || [];
  } catch (error) {
    handleChatError(error, 'load');
    throw error;
  }
};
const sendMessage = async ({ agentId, threadId, text, imageFile }) => {
  if (!agentId || !threadId) {
    const error = new Error("Missing agent, thread, or message text");
    handleChatError(error, 'send');
    return Promise.reject(error);
  }
  if ((threadMessages.value[threadId] || []).length === 0 && text) updateThread(threadId, text);
  try {
    return await agentApi.sendAgentMessage(agentId, { query: text, config: { thread_id: threadId }, meta: {} }, imageFile);
  } catch (error) {
    handleChatError(error, 'send');
    throw error;
  }
};
const isFirstChatEmpty = () => threads.value.length > 0 && (threadMessages.value[threads.value[0].id] || []).length === 0;
const switchToFirstChatIfEmpty = async () => {
  if (isFirstChatEmpty()) {
    await selectChat(threads.value[0].id);
    return true;
  }
  return false;
};
const createNewChat = async () => {
  if (!AgentValidator.validateAgentId(currentAgentId.value, '创建对话') || isProcessing.value) return;
  if (await switchToFirstChatIfEmpty()) return;
  const currentThreadIndex = threads.value.findIndex(thread => thread.id === currentChatId.value);
  if (currentChatId.value && conversations.value.length === 0 && currentThreadIndex === 0) return;
  chatState.creatingNewChat = true;
  try {
    const newThread = await createThread(currentAgentId.value, '新的对话');
    if (newThread) chatState.currentThreadId = newThread.id;
  } catch (error) {
    handleChatError(error, 'create');
  } finally {
    chatState.creatingNewChat = false;
  }
};
const selectChat = async (chatId) => {
  if (!AgentValidator.validateAgentIdWithError(currentAgentId.value, '选择对话', handleValidationError)) return;
  chatState.currentThreadId = chatId;
  chatState.isLoadingMessages = true;
  try {
    await fetchThreadMessages({ agentId: currentAgentId.value, threadId: chatId });
  } catch (error) {
    handleChatError(error, 'load');
  } finally {
    chatState.isLoadingMessages = false;
  }
  await nextTick();
  scrollController.scrollToBottomStaticForce();
};
const deleteChat = async (chatId) => {
  if (!AgentValidator.validateAgentIdWithError(currentAgentId.value, '删除对话', handleValidationError)) return;
  try {
    await deleteThread(chatId);
    if (chatState.currentThreadId === chatId) {
      chatState.currentThreadId = null;
      if (chatsList.value.length > 0) await selectChat(chatsList.value[0].id);
    }
  } catch (error) {
    handleChatError(error, 'delete');
  }
};
const renameChat = async (data) => {
  let { chatId, title } = data;
  if (!AgentValidator.validateRenameOperation(chatId, title, currentAgentId.value, handleValidationError)) return;
  if (title.length > 30) title = title.slice(0, 30);
  try {
    await updateThread(chatId, title);
  } catch (error) {
    handleChatError(error, 'rename');
  }
};
const handleSendMessage = async () => {
  const text = userInput.value.trim();
  if (!text && !selectedImageFile.value) return;
  if (!currentAgent.value || isProcessing.value) return;
  if (!currentChatId.value) {
    try {
      const newThreadTitle = text || '图片消息';
      const newThread = await createThread(currentAgentId.value, newThreadTitle);
      if (newThread) chatState.currentThreadId = newThread.id;
      else { message.error('创建对话失败，请重试'); return; }
    } catch (error) {
      handleChatError(error, 'create');
      return;
    }
  }
  const pendingText = userInput.value;
  const pendingImageFile = selectedImageFile.value;
  userInput.value = '';
  selectedImageFile.value = null;
  if (selectedImagePreviewUrl.value) {
    URL.revokeObjectURL(selectedImagePreviewUrl.value);
    selectedImagePreviewUrl.value = '';
  }
  await nextTick();
  scrollController.scrollToBottom(true);
  const threadId = currentChatId.value;
  const threadState = getThreadState(threadId);
  if (!threadState) return;
  threadState.isStreaming = true;
  resetOnGoingConv(threadId);
  threadState.streamAbortController = new AbortController();
  try {
    const response = await sendMessage({ agentId: currentAgentId.value, threadId, text: pendingText, imageFile: pendingImageFile });
    const reader = response.body.getReader();
    const decoder = new TextDecoder();
    let buffer = '';
    while (true) {
      if (!threadState.streamAbortController || threadState.streamAbortController.signal.aborted) break;
      const { done, value } = await reader.read();
      if (done) break;
      buffer += decoder.decode(value, { stream: true });
      const lines = buffer.split('\n');
      buffer = lines.pop() || '';
      for (const line of lines) {
        if (line.trim() && threadState.streamAbortController && !threadState.streamAbortController.signal.aborted) {
          try {
            const chunk = JSON.parse(line.trim());
            _processStreamChunk(chunk, threadId);
          } catch (e) { console.warn('Failed to parse stream chunk JSON:', e); }
        }
      }
    }
    if (buffer.trim() && threadState.streamAbortController && !threadState.streamAbortController.signal.aborted) {
      try {
        const chunk = JSON.parse(buffer.trim());
        _processStreamChunk(chunk, threadId);
      } catch (e) { console.warn('Failed to parse final stream chunk JSON:', e); }
    }
  } catch (error) {
    if (error.name !== 'AbortError') handleChatError(error, 'send');
  } finally {
    threadState.isStreaming = false;
    threadState.streamAbortController = null;
    resetOnGoingConv(threadId);
  }
};
const handleRenameChat = () => {
  if (!currentChatId.value || !currentThread.value) {
    handleValidationError('请先选择对话');
    return;
  }
  let newTitle = currentThread.value.title;
  Modal.confirm({
    title: '重命名对话',
    content: h('div', { style: { marginTop: '12px' } }, [
      h('input', {
        value: newTitle,
        style: { width: '100%', padding: '4px 8px', border: '1px solid #d9d9d9', borderRadius: '4px' },
        onInput: (e) => { newTitle = e.target.value; }
      })
    ]),
    okText: '确认', cancelText: '取消', onOk: () => renameChat({ chatId: currentChatId.value, title: newTitle }),
  });
};
const handleKeyDown = (e) => { if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); handleSendMessage(); } };
const shareChat = async () => { if (!AgentValidator.validateShareOperation(currentChatId.value, currentAgent.value, handleValidationError)) return; try { const result = await ChatExporter.exportToHTML({ chatTitle: currentThread.value?.title || '新对话', agentName: currentAgent.value?.name || '智能助手', agentDescription: currentAgent.value?.description || '', messages: conversations.value, onGoingMessages: [] }); message.success(`对话已导出为HTML文件: ${result.filename}`); } catch (error) { handleChatError(error, 'export'); } };
const retryMessage = () => {};
const toggleSidebar = () => { uiState.isSidebarOpen = !uiState.isSidebarOpen; localStorage.setItem('chat_sidebar_open', uiState.isSidebarOpen); };
const openAgentModal = () => emit('open-agent-modal');
const logConversationInfo = () => { console.log(currentThread.value); console.group('📜 对话历史消息'); console.log('原始消息数组:', currentThreadMessages.value); console.log('消息总数:', currentThreadMessages.value.length); console.groupEnd(); };
const getLastMessage = (conv) => { if (!conv?.messages?.length) return null; for (let i = conv.messages.length - 1; i >= 0; i--) if (conv.messages[i].type === 'ai') return conv.messages[i]; return null; };
const showMsgRefs = (msg) => msg.isLast ? ['copy'] : false;

const loadChatsList = async () => {
  const agentId = currentAgentId.value;
  if (!agentId) {
    threads.value = [];
    chatState.currentThreadId = null;
    return;
  }
  try {
    await fetchThreads(agentId);
    if (currentAgentId.value !== agentId) return;
    if (chatState.currentThreadId && !threads.value.find(t => t.id === chatState.currentThreadId)) chatState.currentThreadId = null;
    if (threads.value.length > 0 && !chatState.currentThreadId) await selectChat(threads.value[0].id);
  } catch (error) {
    handleChatError(error, 'load');
  }
};
const initAll = async () => {
  try {
    if (!agentStore.isInitialized) await agentStore.initialize();
  } catch (error) {
    handleChatError(error, 'load');
  }
};
onMounted(async () => {
  await initAll();
  scrollController.enableAutoScroll();
});
watch(currentAgentId, async (newAgentId, oldAgentId) => {
  if (newAgentId !== oldAgentId) {
    chatState.currentThreadId = null;
    threadMessages.value = {};
    resetOnGoingConv();
    if (newAgentId) await loadChatsList();
    else threads.value = [];
  }
}, { immediate: true });
watch(conversations, () => {
  if (isProcessing.value) scrollController.scrollToBottom();
}, { deep: true, flush: 'post' });
</script>

<style lang="less" scoped>
@import '@/assets/css/main.css';
.chat-container { display: flex; width: 100%; height: 100%; position: relative; }
.sidebar-backdrop { display: none; position: absolute; top: 0; left: 0; right: 0; bottom: 0; background-color: rgba(0, 0, 0, 0.4); z-index: 99; animation: fadeIn 0.3s ease; }
.floating-sidebar { position: absolute !important; z-index: 100; height: 100%; left: 0; top: 0; transform: translateX(0); transition: transform 0.3s ease; width: 80% !important; max-width: 300px; &.no-transition { transition: none !important; } &.collapsed { transform: translateX(-100%); } }
.chat { position: relative; flex: 1; display: flex; flex-direction: column; overflow-x: hidden; background: white; box-sizing: border-box; overflow-y: scroll; transition: all 0.3s ease; .chat-header { user-select: none; position: sticky; top: 0; z-index: 10; background-color: white; height: var(--header-height); display: flex; justify-content: space-between; align-items: center; padding: 1rem 8px; border-bottom: 1px solid var(--main-20); .header__left, .header__right, .header__center { display: flex; align-items: center; } .header__center { position: relative; display: flex; align-items: center; gap: 8px; .center-title { max-width: 200px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; } .rename-button { display: flex; align-items: center; justify-content: center; width: 24px; height: 24px; border-radius: 4px; cursor: pointer; opacity: 0; transition: all 0.2s ease; &.visible { opacity: 1; } &:hover { background-color: var(--gray-100); } } } } .nav-btn { height: 2.5rem; display: flex; justify-content: center; align-items: center; border-radius: 8px; color: var(--gray-900); cursor: pointer; font-size: 15px; width: auto; padding: 0.5rem 1rem; transition: background-color 0.3s; .text { margin-left: 10px; } &:hover { background-color: var(--main-20); } .nav-btn-icon { width: 1.5rem; height: 1.5rem; } } }
.chat-examples { padding: 0 50px; text-align: center; position: absolute; top: 15%; width: 100%; z-index: 9; animation: slideInUp 0.5s ease-out; h1 { margin-bottom: 20px; font-size: 1.3rem; color: var(--gray-1000); } p { font-size: 1.1rem; color: var(--gray-700); } .agent-icons { height: 180px; } .disclaimer-note { font-size: 12px; color: #aaa; margin-top: 12px; text-align: center; } .example-questions { margin-top: 16px; text-align: center; .example-title { font-size: 0.85rem; color: var(--gray-600); margin-bottom: 12px; } .example-chips { display: flex; flex-wrap: wrap; gap: 8px; justify-content: center; } .example-chip { padding: 6px 12px; background: var(--gray-25); border-radius: 16px; cursor: pointer; font-size: 0.8rem; color: var(--gray-700); transition: all 0.15s ease; white-space: nowrap; max-width: 200px; overflow: hidden; text-overflow: ellipsis; &:hover { border-color: var(--main-200); color: var(--main-700); box-shadow: 0 0px 4px rgba(0, 0, 0, 0.03); } &:active { transform: translateY(0); box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1); } } } .inputer-init { margin: 20px auto; width: 90%; max-width: 800px; } }
.chat-loading { padding: 0 50px; text-align: center; position: absolute; top: 20%; width: 100%; z-index: 9; animation: slideInUp 0.5s ease-out; span { margin-left: 8px; color: var(--gray-700); } }
.chat-box { width: 100%; max-width: 800px; margin: 0 auto; flex-grow: 1; padding: 1rem 2rem; display: flex; flex-direction: column; }
.conv-box { display: flex; flex-direction: column; gap: 4px; }
.bottom { position: sticky; bottom: 0; width: 100%; margin: 0 auto; padding: 4px 2rem 0 2rem; background: white; .message-input-wrapper { width: 100%; max-width: 800px; margin: 0 auto; .bottom-actions { display: flex; justify-content: center; align-items: center; } .note { font-size: small; color: #ccc; margin: 4px 0; user-select: none; } } }
.conversation-list::-webkit-scrollbar, .chat::-webkit-scrollbar { position: absolute; width: 4px; height: 4px; }
.conversation-list::-webkit-scrollbar-track, .chat::-webkit-scrollbar-track { background: transparent; border-radius: 4px; }
.conversation-list::-webkit-scrollbar-thumb, .chat::-webkit-scrollbar-thumb { background: var(--gray-400); border-radius: 4px; &:hover { background: rgb(100, 100, 100); } }
.loading-dots { display: inline-flex; align-items: center; justify-content: center; gap: 3px; div { width: 6px; height: 6px; background: linear-gradient(135deg, var(--main-color), var(--main-700)); border-radius: 50%; animation: dotPulse 1.4s infinite ease-in-out both; box-shadow: 0 1px 3px rgba(59, 130, 246, 0.3); &:nth-child(1) { animation-delay: -0.32s; } &:nth-child(2) { animation-delay: -0.16s; } &:nth-child(3) { animation-delay: 0s; } } }
.generating-status { display: flex; justify-content: flex-start; padding: 1rem 0; animation: fadeInUp 0.4s ease-out; transition: all 0.2s; }
.generating-indicator { display: flex; align-items: center; padding: 0.75rem 0rem; .generating-text { margin-left: 12px; color: var(--gray-700); font-size: 14px; font-weight: 500; letter-spacing: 0.025em; } }
.toggle-sidebar { cursor: pointer; &.nav-btn { height: 2.5rem; display: flex; justify-content: center; align-items: center; border-radius: 8px; color: var(--gray-900); cursor: pointer; font-size: 15px; width: auto; padding: 0.5rem 1rem; transition: background-color 0.3s; overflow: hidden; .text { margin-left: 10px; } &:hover { background-color: var(--main-20); } .nav-btn-icon { width: 1.5rem; height: 1.5rem; } } }
@keyframes dotPulse { 0%, 80%, 100% { transform: scale(0.8); opacity: 0.5; } 40% { transform: scale(1.1); opacity: 1; } }
@keyframes shimmer { 0% { left: -100%; } 100% { left: 100%; } }
@keyframes swing-in-top-fwd { 0% { transform: rotateX(-100deg); transform-origin: top; opacity: 0; } 100% { transform: rotateX(0deg); transform-origin: top; opacity: 1; } }
@keyframes slideInUp { from { transform: translateY(20px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
@keyframes fadeInUp { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
@keyframes fadeInDown { from { opacity: 0; transform: translateY(-10px); } to { opacity: 1; transform: translateY(0); } }
@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
@keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

@media (max-width: 768px) {
  .sidebar-backdrop {
    display: block;
  }
  .chat-box {
    padding: 1rem;
  }
  .bottom {
    padding: 0.5rem;
    margin-top: auto;
    background: #f9fafb;
    border-top: 1px solid #e5e7eb;
  }
  .chat-header {
    padding: 0.75rem 1rem !important;
    border-bottom: 1px solid #e5e7eb;
    height: 56px;
    .header__left .nav-btn, .header__right .nav-btn {
      padding: 0.5rem !important;
      width: 36px;
      height: 36px;
      border-radius: 50%;
    }
    .header__left .toggle-sidebar .icon {
      content: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="4" x2="20" y1="12"/><line x1="4" x2="20" y1="6"/><line x1="4" x2="20" y1="18"/></svg>');
    }
    .header__right .newchat .icon {
      content: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14"/><path d="M12 5v14"/></svg>');
    }
    .header__right .nav-btn:not(.newchat) {
      display: none;
    }
    .header__left .nav-btn .text, .header__right .nav-btn .text {
      display: none;
    }
    .header__center {
      position: absolute;
      left: 50%;
      transform: translateX(-50%);
      .center-title {
        font-size: 1rem;
        font-weight: 600;
        color: #111827;
      }
      .rename-button {
        display: none;
      }
    }
  }
  .floating-sidebar {
    position: fixed;
    z-index: 100;
    height: 100%;
    left: 0;
    top: 0;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
    transform: translateX(0);
    transition: transform 0.3s ease;
    width: 80% !important;
    max-width: 300px;
    &.collapsed {
      transform: translateX(-100%);
    }
  }
  .chat-sidebar.collapsed {
    width: 0;
    border: none;
  }
}
.hide-text { display: none; }

.disclaimer-and-feedback {
  /* --- 核心修改：将 flex 布局改为 block --- */
  display: block; /* 或者 flex + flex-direction: column */
  font-size: 12px;
  color: #aaa;
  margin-top: 12px;
  text-align: center;

  .note {
    margin: 0;
    margin-bottom: 4px; /* 添加一点底部间距 */
  }

  .feedback-link {
    color: #aaa;
    text-decoration: underline;

    &:hover {
      color: var(--main-color);
    }
  }
}

/* 移除不再需要的按钮样式 */
.quick-start-actions {
  display: none;
}
.action-description {
  display: none;
}
</style>