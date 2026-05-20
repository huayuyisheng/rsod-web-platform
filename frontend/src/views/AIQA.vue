<template>
  <div class="aiqa-page">
    <div class="page-header">
      <div class="breadcrumb">
        <span>工作台</span>
        <span class="separator">›</span>
        <span class="active">AI 问答</span>
      </div>
      <h1 class="page-title">AI 智能问答</h1>
      <p class="page-subtitle">基于检测结果的智能分析与问答</p>
    </div>

    <div class="chat-container">
      <div class="chat-messages" ref="chatBox">
        <div v-if="messages.length === 0" class="welcome-message">
          <el-icon :size="48" class="welcome-icon"><ChatDotRound /></el-icon>
          <h3>欢迎使用 AI 问答</h3>
          <p>您可以询问关于检测结果、遥感影像分析等问题</p>
          <div class="quick-questions">
            <el-tag
              v-for="q in quickQuestions"
              :key="q"
              class="quick-tag"
              @click="sendQuickQuestion(q)"
            >
              {{ q }}
            </el-tag>
          </div>
        </div>
        <div
          v-for="(msg, index) in messages"
          :key="index"
          class="message-row"
          :class="msg.role"
        >
          <div class="message-avatar">
            <el-icon v-if="msg.role === 'user'" :size="20"><User /></el-icon>
            <el-icon v-else :size="20"><Cpu /></el-icon>
          </div>
          <div class="message-bubble">{{ msg.content }}</div>
        </div>
      </div>

      <div class="chat-input">
        <el-input
          v-model="inputText"
          type="textarea"
          :rows="2"
          placeholder="输入您的问题..."
          @keydown.enter.exact.prevent="sendMessage"
        />
        <el-button
          type="primary"
          :disabled="!inputText.trim() || sending"
          @click="sendMessage"
          style="margin-top: 8px"
        >
          {{ sending ? "发送中..." : "发送" }}
        </el-button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, nextTick } from "vue";
import { ElMessage } from "element-plus";
import { ChatDotRound, User, Cpu } from "@element-plus/icons-vue";

const chatBox = ref(null);
const inputText = ref("");
const sending = ref(false);
const messages = ref([]);

const quickQuestions = [
  "检测结果是否准确？",
  "如何提高检测精度？",
  "遥感影像有哪些常见目标？",
  "模型支持哪些类别？",
];

const sendQuickQuestion = (question) => {
  inputText.value = question;
  sendMessage();
};

const sendMessage = async () => {
  const text = inputText.value.trim();
  if (!text || sending.value) return;

  messages.value.push({ role: "user", content: text });
  inputText.value = "";
  sending.value = true;

  await nextTick();
  if (chatBox.value) {
    chatBox.value.scrollTop = chatBox.value.scrollHeight;
  }

  try {
    // Day3 will replace with real AI API call
    setTimeout(() => {
      messages.value.push({
        role: "assistant",
        content: "感谢您的提问！AI 问答功能将在后续版本中接入大语言模型，提供基于检测结果的智能分析。",
      });
      sending.value = false;
      nextTick(() => {
        if (chatBox.value) {
          chatBox.value.scrollTop = chatBox.value.scrollHeight;
        }
      });
    }, 1000);
  } catch (error) {
    ElMessage.error("发送失败，请稍后重试");
    sending.value = false;
  }
};
</script>

<style scoped>
.aiqa-page {
  padding: 24px;
  height: calc(100vh - 48px);
  display: flex;
  flex-direction: column;
}

.page-header {
  margin-bottom: 20px;
  flex-shrink: 0;
}

.breadcrumb {
  font-size: 13px;
  color: #999;
  margin-bottom: 8px;
}

.breadcrumb .separator {
  margin: 0 6px;
}

.breadcrumb .active {
  color: #333;
}

.page-title {
  font-size: 22px;
  font-weight: 600;
  color: #1a1a2e;
  margin-bottom: 6px;
}

.page-subtitle {
  font-size: 14px;
  color: #666;
}

.chat-container {
  flex: 1;
  display: flex;
  flex-direction: column;
  background: #fff;
  border-radius: 8px;
  overflow: hidden;
}

.chat-messages {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
}

.welcome-message {
  text-align: center;
  padding: 60px 20px;
}

.welcome-icon {
  color: #4fc3f7;
  margin-bottom: 16px;
}

.welcome-message h3 {
  font-size: 18px;
  color: #333;
  margin-bottom: 8px;
}

.welcome-message p {
  font-size: 14px;
  color: #999;
  margin-bottom: 20px;
}

.quick-questions {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  justify-content: center;
}

.quick-tag {
  cursor: pointer;
  transition: all 0.2s;
}

.quick-tag:hover {
  background-color: #4fc3f7;
  color: #fff;
  border-color: #4fc3f7;
}

.message-row {
  display: flex;
  gap: 10px;
  margin-bottom: 16px;
}

.message-row.user {
  flex-direction: row-reverse;
}

.message-avatar {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: #f0f0f5;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.message-row.user .message-avatar {
  background: #4fc3f7;
  color: #fff;
}

.message-bubble {
  max-width: 70%;
  padding: 10px 14px;
  border-radius: 12px;
  font-size: 14px;
  line-height: 1.5;
  background: #f5f6fa;
  color: #333;
}

.message-row.user .message-bubble {
  background: #4fc3f7;
  color: #fff;
}

.chat-input {
  padding: 16px 20px;
  border-top: 1px solid #f0f0f5;
}
</style>